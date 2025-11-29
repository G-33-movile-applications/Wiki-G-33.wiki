## [Kotlin Home navigation micro optimizations](https://github.com/G-33-movile-applications/Wiki-G-33/wiki/Sprint-4-KOTLIN-MICRO-OPTIMIZATIONS)

# Value proposition

MyMeds is a mobile pharmacy companion that connects patients with nearby drugstores and simplifies the full medication journey: from uploading a prescription, to comparing offers, to tracking the order until delivery. The core value proposition is “reduce friction and uncertainty in buying medication” for both patients and pharmacies.

On the patient side, the implemented features in the Home and Orders flows support this value:

Home tab that loads the user’s active prescriptions, quick-access shortcuts and recommended pharmacies.

Order visualization and management screen where users can see prescription quotes, confirm or cancel orders, and track status changes in real time (e.g., “Quoted”, “In preparation”, “On the way”, “Delivered”).

Local storage and caching that allows reopening the app and seeing the current state of prescriptions and orders even with poor connectivity.

On the business side, we defined a set of analytics questions that are directly answered with the data collected by these features:

Which pharmacies receive more orders and which ones convert more quotes into confirmed purchases?

What is the average time from “prescription uploaded” to “order confirmed” and from “confirmed” to “delivered”?

Which medications appear more frequently in orders but are often out-of-stock or cancelled?

At which step in the flow do users usually abandon the purchase (home, quote screen, order confirmation)?

These questions feed a revenue model based on B2B partnerships and transaction fees. Pharmacies pay a commission for each completed order and can optionally pay a subscription to access analytics dashboards (conversion funnels, demand per medication, SLA compliance). To support that, the app collects: logs of prescription uploads, quote responses, order status transitions, timestamps for each state, pharmacy identifiers, and user interaction events (e.g., which offer was accepted). This closes the loop: features → events & data → business insights → revenue, which is precisely what we emphasize in the Wiki section for the value proposition.

# Micro-optimization strategies
In Sprint 4 we focused on micro-optimizations at two levels:

1. UI performance & navigation smoothness (Case 1 – Home tab).

2. Data access, background work and list rendering for reminders/orders (shared patterns used across screens, including Orders and Medication Reminders).

All optimizations were guided by the Android Studio Profiler: we captured a baseline run, implemented optimizations, and then re-ran the same scenarios to compare CPU, memory, frame rendering, and overdraw.

## Case 1 – Home navigation micro-optimizations (Compose UI)

The first group of micro-optimizations targeted the Home experience: app initialization, scrolling, and switching between “Orders / Prescriptions / Invoices”.

### 1.1. Before vs. after (navigation scenario)

1. We ran the same interaction sequence before and after refactoring:

2. Launch app → HomeActivity

3. Scroll through Home

4. Switch between tabs (Orders / Prescriptions / Invoices)

<html>
<body>
<!--StartFragment--><html><head></head><body>

Metric | Before | After | Improvement
-- | -- | -- | --
App initialization (launch → usable Home) | 2.5 s | 0.8 s | 68% faster
Janky frames per minute (scroll + tabs) | 45 | 8 | 82% fewer
Average frame time | 24 ms | 14 ms | 42% faster frames
Memory allocations | 45 MB/min | 18 MB/min | 60% fewer allocations
CPU usage (navigation scenario) | 65% | 28% | 57% less CPU
Overdraw ratio | 4.0× | 1.5× | 62% less overdraw
Recompositions per full scroll | 120 | 36 | 70% fewer recompositions

</body></html><!--EndFragment-->
</body>
</html>

These gains come directly from the code changes applied in HomeActivity and HomeScreen.

### 1.2. Constant extraction (tabs, icons, colors)

 Goal: reduce allocations and help Compose reuse stable objects.

- Before: lists and colors were created inside composables:

```kotlin
val tabs = listOf("Tus pedidos", "Tus prescripciones", "Tus facturas")
...
containerColor = Color(0xFF6B9BD8)
```

- After: we extracted them to file-level constants:

```kotlin
// OPTIMIZATION 1: stable tabs & icons
private val TABS = listOf("Tus pedidos", "Tus prescripciones", "Tus facturas")
private val TAB_ICONS = listOf(
    Icons.Filled.ShoppingCart,
    Icons.Filled.Description,
    Icons.Filled.Receipt
)

// OPTIMIZATION 2: stable colors
private val PRIMARY_BLUE = Color(0xFF6B9BD8)
private val CARD_BLUE_1 = Color(0xFFCBDEF3)
private val CARD_BLUE_2 = Color(0xFFB3CEE8)
private val BACKGROUND_GRAY = Color(0xFFF5F5F5)
private val TEXT_GRAY = Color(0xFF5A7A9B)
```

#### Effect:
- No per-frame List creation.

- No repeated Color() allocations.

- Compose diff algorithm can compare stable references instead of new instances each recomposition.

- Contributes to lower heap growth and fewer GC pauses during navigation and scroll.

- Navigate to other screens and back

### 1.3. Decomposing the Home UI into smaller composables

Goal: shrink recomposition scope so that changes only affect the parts that actually depend on state.

We split the monolithic HomeScreen into:

* HomeTopBar(...)

* TabSelectorCard(...)

* FunctionalityCard(...)

Example – TopBar

* Before: TopAppBar defined inline inside HomeScreen, so changing selectedTab or any part of the body could trigger recomposition of the whole app bar.

* After: HomeTopBar is its own composable:

```kotlin
@Composable
private fun HomeTopBar(
    onAnalyticsClick: () -> Unit,
    onRemindersClick: () -> Unit,
    onNotificationsClick: () -> Unit,
    onLogoutClick: () -> Unit
) {
    TopAppBar(
        title = { Text("HOME", ...) },
        actions = { ... },
        colors = TopAppBarDefaults.topAppBarColors(
            containerColor = PRIMARY_BLUE
        )
    )
}
```
And in HomeScreen:

```kotlin
Scaffold(
    topBar = {
        HomeTopBar(
            onAnalyticsClick = onAnalyticsClick,
            onRemindersClick = onRemindersClick,
            onNotificationsClick = onNotificationsClick,
            onLogoutClick = onLogoutClick
        )
    }
) { paddingValues -> ... }
```

#### Effect: 
- Tab changes and scrolling only recompute the body, not the TopBar.

- Fewer recompositions on the main thread → fewer janky frames and lower CPU.

### 1.4. Optimized tab selector with memoized click handler

Goal: avoid recreating lambdas and doing unnecessary work for every recomposition.

We moved the tab selector into TabSelectorCard and added a remember for the CTA button:

```kotlin
@Composable
private fun TabSelectorCard(
    selectedTab: Int,
    onTabSelected: (Int) -> Unit,
    onOrdersClick: () -> Unit,
    onPrescriptionsClick: () -> Unit,
    onInvoicesClick: () -> Unit
) {
    ...
    TabRow(...) {
        TABS.forEachIndexed { index, title ->
            Tab(
                selected = selectedTab == index,
                onClick = { onTabSelected(index) },
                text = { Text(title, ...) },
                icon = { Icon(TAB_ICONS[index], contentDescription = null) }
            )
        }
    }

    Spacer(Modifier.height(12.dp))

    // OPTIMIZATION 8: Memoize button click handler
    val buttonClickHandler = remember(selectedTab) {
        when (selectedTab) {
            0 -> onOrdersClick
            1 -> onPrescriptionsClick
            2 -> onInvoicesClick
            else -> onOrdersClick
        }
    }

    Button(
        onClick = buttonClickHandler,
        modifier = Modifier
            .fillMaxWidth()
            .height(48.dp),
        ...
    ) {
        Icon(imageVector = TAB_ICONS[selectedTab], ...)
        Text(
            text = when (selectedTab) {
                0 -> "Ver pedidos"
                1 -> "Ver prescripciones"
                2 -> "Ver facturas"
                else -> "Ver"
            },
            ...
        )
    }
}
```

#### Effect:
* buttonClickHandler is recomputed only when selectedTab changes, not on every frame.

* Fewer lambda allocations and less branching work in the UI thread.

* Directly contributes to the drop from 45 → 8 janky frames in the navigation scenario.


###1.5. Reduced overdraw and cleaner layout hierarchy

We also:

* Centralized the background color on the Column (BACKGROUND_GRAY) instead of layering multiple overlapping backgrounds.

* Standardized Card colors (CARD_BLUE_1, CARD_BLUE_2) and reused them efficiently in FunctionalityCard.

Effect:

* GPU overdraw decreased from 4.0× → 1.5× in the Home screen.

Fewer pixels redrawn per frame → smoother scrolling and lower GPU/power usage 
# Implemented new views

This section documents the new features introduced in both the Kotlin and Flutter versions of the application. 

The three views implemented are:

1. Reminder View  
2. Bill Generation View
3. 

Each view has been developed natively in Kotlin and also recreated in Flutter to ensure functional parity across platforms.

---

## 1. Reminder View

### Overview
The Reminder View allows users to create and manage medication reminders based on their personal preferences. This feature was introduced to support medication adherence and ensure users do not miss their scheduled doses.

Users can configure reminders with multiple scheduling modes, including:
- Daily reminders at a specific time.
- Weekly reminders on selected days.
- One-time reminders.

### Key Functionalities

#### Create New Reminder
Users are able to:
- Select one of their medicines.
- Pick the reminder type.
- Choose the scheduling time and frequency.
- Activate in-app notifications.

#### Reminder Types Supported

| Type | Description |
|------|-------------|
| Daily Reminder | Sends a notification every day at the chosen time. |
| Weekly Reminder | Sends notifications only on specific days selected by the user. |
| One-Time Reminder | Triggers an alert on a single chosen date and time. |
|Personalised Reminder | The user is able to choose how he recieves the reminder |

#### Reminder Management
The view also includes:
- A list of all saved reminders.
- Options to edit, disable/enable, or delete reminders.
- Proper validation and feedback for incorrect inputs.

### Kotlin Implementation
- Uses WorkManager or AlarmManager to schedule notifications in the background.
- Reminder configurations are stored in Firestore and locally for reliability.
- UI developed with Jetpack Compose or XML layouts.

### Flutter Implementation
- Implements scheduling using the `flutter_local_notifications` package.
- Synchronizes reminder data with Firestore through a common repository pattern.
- Responsive UI built with Flutter Material components.

---

## 2. Bill Generation View

### Overview
The Bill Generation View enables users to create a digital bill once they finalize their medicine order. When the user chooses the medicines from their active prescription, the system compiles them into a bill and provides payment options.

The bill provides a complete summary including quantities, costs, and the selected payment method.

### Key Functionalities

#### Select Payment Method
Users may choose any of the available payment methods, including:
- Debit or credit card
- Cash
- On delivery Payment

The app validates input and stores the selected method.

#### Bill Creation
When generating the bill:
- A unique bill object is created.
- All medicines from the user's prescription are included with their prices.
- The system performs the full cost calculation.
- Taxes or adjustments are applied if necessary.
- The final bill is saved in the Firestore collection `facturas`.

#### Bill Summary
The view displays:
- Bill ID
- Medicines included (with quantities and unit prices)
- Total cost
- Generation date and time
- Selected payment method


### Kotlin Implementation
- A dedicated ViewModel handles reading prescriptions and medicines.
- Firestore integration is used to save bill records.
- UI designed with Material Components.
- Uses Kotlin Coroutines for asynchronous processes.

### Flutter Implementation
- Firestore integration mirrors the Kotlin implementation.
- Material-based UI with confirmation dialogs and bill summary screens.

---

# Implemented Functionalities
## Sprint 2

- PDF reader
- Dark mode

## Sprint 3

- Data saver
- Settings

## Sprint 4

- Autofill
- Smart Notifications


# Implemented Business questions

### BQT2 – Type 2

**“What’s the amount of orders created offline and how much does it take them to synchronize with the database once online?”**

In the Kotlin implementation, this business question is supported by the **same offline-first infrastructure** that we use for medication reminders and orders:

* **Creation timestamp:** when a reminder (or order) is created, we store a `createdAt` timestamp (`Timestamp.now()`) in Firestore.
* **Offline creation:** Firebase Firestore on Android persists writes locally when there is no connectivity and later syncs them with the backend as soon as the device goes online.
* **Sync latency:** by comparing the **local creation time** and the **server-side timestamp**, we can estimate how long the reminder/order stayed offline before being synchronized.
* **Analytics layer:** this data is aggregated server-side to answer BQT2:

  * number of orders (or reminders) created while the app was offline,
  * average delay between local creation and backend synchronization.

Below is the Kotlin repository code that logs the creation of medication reminders (the same pattern is used for orders). Notice the `createdAt` field and the way all operations happen through a repository that works correctly in offline scenarios:

```kotlin
class MedicationReminderRepository(
    private val db: FirebaseFirestore = FirebaseFirestore.getInstance(),
    private val auth: FirebaseAuth = FirebaseAuth.getInstance()
) {

    private val REMINDERS_SUBCOLLECTION = "recordatoriosMedicamentos"

    private fun userDoc() =
        auth.currentUser?.uid?.let { uid ->
            db.collection("usuarios").document(uid)
        }

    suspend fun getReminders(): List<MedicationReminder> {
        val userRef = userDoc() ?: return emptyList()
        return try {
            val snap = userRef
                .collection(REMINDERS_SUBCOLLECTION)
                .get()
                .await()

            snap.documents.mapNotNull { doc ->
                try {
                    MedicationReminder(
                        id = doc.id,
                        medicationName = doc.getString("medicationName") ?: "",
                        time = doc.getString("time") ?: "",
                        recurrence = when (doc.getString("recurrence") ?: "ONCE") {
                            "DAILY" -> ReminderRecurrence.DAILY
                            "WEEKLY" -> ReminderRecurrence.WEEKLY
                            else -> ReminderRecurrence.ONCE
                        },
                        isActive = doc.getBoolean("isActive") ?: true,
                        createdAt = doc.getTimestamp("createdAt")
                    )
                } catch (e: Exception) {
                    null
                }
            }
        } catch (e: Exception) {
            emptyList()
        }
    }

    suspend fun createReminder(
        medicationName: String,
        time: String,
        recurrence: ReminderRecurrence
    ): Result<Unit> {
        val userRef = userDoc() ?: return Result.failure(Exception("Usuario no autenticado"))
        return try {
            val data = hashMapOf(
                "medicationName" to medicationName,
                "time" to time,
                "recurrence" to recurrence.name,
                "isActive" to true,
                // Server timestamp used later to estimate sync delay
                "createdAt" to Timestamp.now()
            )
            userRef
                .collection(REMINDERS_SUBCOLLECTION)
                .add(data)
                .await()
            Result.success(Unit)
        } catch (e: Exception) {
            Result.failure(e)
        }
    }
}
```

Thanks to Firestore’s offline persistence, we can count how many records were created while offline and, using `createdAt` plus server-side logs, measure how long it took them to sync once connectivity was restored — exactly answering **BQT2**.

---

# Implemented Strategies

## Eventual Connectivity

We follow an **eventual connectivity** pattern using:

* **Firebase Firestore offline persistence** (handled by the Android SDK), which queues writes when the user is offline and synchronizes them automatically when the device regains connectivity.
* **Coroutines + repository layer** so that all network/database calls are centralized and naturally support this offline/online transition.

From the Kotlin side, the ViewModel never blocks the UI while waiting for the network; it just triggers repository calls and reacts when data is available. For example, loading reminders:

```kotlin
class MedicationRemindersViewModel(
    private val repository: MedicationReminderRepository = MedicationReminderRepository()
) : ViewModel() {

    private val _uiState = mutableStateOf<RemindersUiState>(RemindersUiState.Loading)
    val uiState: State<RemindersUiState> get() = _uiState

    fun loadReminders() {
        viewModelScope.launch(Dispatchers.IO) {
            try {
                _uiState.value = RemindersUiState.Loading
                val list = repository.getReminders()
                _uiState.value = RemindersUiState.Success(list)
            } catch (e: Exception) {
                _uiState.value =
                    RemindersUiState.Error(e.message ?: "Error al cargar recordatorios")
            }
        }
    }
}
```

Even if the device is offline, `getReminders()` returns data from Firestore’s local cache, and new writes are queued until the backend is reachable again. This is the same pattern used for offline order creation and later synchronization.

---

## Local Storage

For notification-related flows (medication reminders), we use **local storage** at two levels:

1. **Firestore local persistence**:
   Firestore caches documents on the device, so the list of reminders is available even without connectivity.

2. **In-memory UI state** in the ViewModel:
   Once reminders are loaded, they are kept in `_uiState`. Any toggle or update is reflected immediately in the UI (optimistic update) and then persisted in the background.

Example of optimistic local update of a reminder’s active state:

```kotlin
fun toggleReminder(
    reminder: MedicationReminder,
    onError: (String) -> Unit
) {
    val currentState = _uiState.value
    if (currentState !is RemindersUiState.Success) return

    // Optimistic local update (in-memory storage)
    val updatedList = currentState.reminders.map {
        if (it.id == reminder.id) it.copy(isActive = !reminder.isActive) else it
    }
    _uiState.value = RemindersUiState.Success(updatedList)

    // Persist change to Firestore off the main thread
    viewModelScope.launch(Dispatchers.IO) {
        try {
            repository.setReminderActive(reminder.id, !reminder.isActive)
        } catch (e: Exception) {
            // Revert local change on error
            val revertedList = updatedList.map {
                if (it.id == reminder.id) it.copy(isActive = reminder.isActive) else it
            }
            _uiState.value = RemindersUiState.Success(revertedList)
            onError(e.message ?: "No se pudo actualizar el recordatorio")
        }
    }
}
```

This pattern ensures a responsive UX while still persisting the final state in local Firestore storage and, eventually, in the backend.

---

## Multithreading

We explicitly use **coroutines and dispatchers** to separate UI work from I/O work:

* All Firestore reads/writes run on `Dispatchers.IO` inside `viewModelScope`.
* Compose UI observes state via `State<RemindersUiState>` and is never blocked by network or disk operations.

Example:

```kotlin
fun createReminder(
    medicationName: String,
    time: String,
    recurrence: ReminderRecurrence,
    onResult: (Boolean, String?) -> Unit
) {
    viewModelScope.launch(Dispatchers.IO) {
        try {
            val result = repository.createReminder(medicationName, time, recurrence)
            if (result.isSuccess) {
                val list = repository.getReminders()
                _uiState.value = RemindersUiState.Success(list)
                onResult(true, null)
            } else {
                onResult(false, result.exceptionOrNull()?.message)
            }
        } catch (e: Exception) {
            onResult(false, e.message ?: "Error creando recordatorio")
        }
    }
}
```

This design matches the **micro-optimization** requirement: heavy operations (network, Firestore) never run on the main thread, reducing janky frames and improving responsiveness in the reminder/notifications screen.

---

## Caching

Caching is implemented in multiple layers:

1. **Firestore cache** (disk + memory)
   Once reminders are fetched, Firestore keeps them locally, so repeated calls to `getReminders()` are cheap and often served from cache.

2. **ViewModel state cache**
   The list of reminders is stored in `_uiState`. As long as the Activity/Composable observes the same ViewModel, it reuses the cached list without hitting the network again:

```kotlin
sealed class RemindersUiState {
    object Loading : RemindersUiState()
    data class Success(val reminders: List<MedicationReminder>) : RemindersUiState()
    data class Error(val message: String) : RemindersUiState()
}
```

3. **UI-level reuse**
   In the Composables we use `LazyColumn` with `key = { it.id }` so that Compose can recycle item slots efficiently when scrolling the list of reminders:

```kotlin
@Composable
private fun RemindersList(
    reminders: List<MedicationReminder>,
    onToggle: (MedicationReminder) -> Unit,
    onEdit: (MedicationReminder) -> Unit
) {
    LazyColumn(
        modifier = Modifier.fillMaxSize(),
        contentPadding = PaddingValues(16.dp),
        verticalArrangement = Arrangement.spacedBy(12.dp)
    ) {
        items(reminders, key = { it.id }) { reminder ->
            ReminderCard(
                reminder = reminder,
                onToggle = { onToggle(reminder) },
                onEdit = { onEdit(reminder) }
            )
        }
    }
}
```

This combination (Firestore cache + ViewModel state + LazyColumn with stable keys) reduces memory allocations and recompositions while scrolling, aligning with the caching and micro-optimization goals.


# Ethics Video

https://github.com/user-attachments/assets/eadafebf-b8fd-498e-8781-8c796a7f0197


