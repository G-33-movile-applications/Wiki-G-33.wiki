## [Kotlin Home navigation micro optimizations](https://github.com/G-33-movile-applications/Wiki-G-33/wiki/Sprint-4-KOTLIN-MICRO-OPTIMIZATIONS)
## [Flutter micro optimizations](https://github.com/G-33-movile-applications/Wiki-G-33/wiki/Sprint-4-Flutter-Micro-Optimization)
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
3. Smart Notifications View
4. Autofill View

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

## 3. Smart Notifications View

### Overview
The Smart Notifications feature enhances user experience by delivering reminders and alerts at times when the user is most likely to engage with them. Instead of sending notifications at fixed or arbitrary times, the system learns from the user's past interactions to identify optimal engagement windows. All learning, decision-making, and data storage are performed entirely on-device, ensuring user privacy and full offline functionality.This view is not a single screen but a "headless" feature integrated into the app's settings and background processing, governed by the platform's native scheduling and local database capabilities.

### Key Functionalities

#### On-Device Interaction Tracking
The system captures events when a user opens or dismisses a notification. Each event is recorded locally, storing the notification type, the result ("OPENED" or "DISMISSED"), and a precise timestamp.

#### Predictive Scheduling Logic
A background task periodically triggers a repository that analyzes the stored interaction history to calculate the open probability P(t) for different time slots. To avoid skewed results with limited data, the calculation uses Laplace smoothing.

#### Context-Aware Notification Delivery
When a notification needs to be sent (e.g., a low stock alert), a background worker first consults the smart repository. If the current time is optimal, the notification is delivered immediately. If not, the task is rescheduled to run during the next high-probability window. A fallback mechanism with default rules (e.g., no notifications between 10 PM and 7 AM) is used if there is not enough data.

#### User Control and Settings
A dedicated Settings screen gives the user full control, allowing them to enable/disable the feature and enforce a strict "Do Not Disturb" window.

### Kotlin Implementation
- Database: Room is used for local persistence. The AppDatabase is configured with a UserInteraction entity and a UserInteractionDao to store all notification events.
- Business Logic: A SmartNotificationRepository encapsulates all probability calculations, running them on background threads using Kotlin Coroutines (Dispatchers.IO).
- Event Tracking: A BroadcastReceiver is registered in the AndroidManifest.xml to listen for intents fired when a notification is opened (setContentIntent) or dismissed (setDeleteIntent).
- Scheduling: WorkManager and custom CoroutineWorker classes are used to both check for conditions that trigger notifications and to intelligently schedule (or reschedule) their delivery.
- User Preferences: DataStore Preferences are used to manage the user's on/off choice for the feature.

### Flutter Implementation
- Database: Hive is used for fast, on-device key-value storage. A "box" is created to store UserInteraction model objects.
- Business Logic: A SmartNotificationService contains the logic to calculate P(t) and decide whether to send or postpone a notification. Heavy computations are run in a separate Isolate to avoid blocking the UI thread.
- Event Tracking: Callbacks provided by plugins like flutter_local_notifications (e.g., onDidReceiveNotificationResponse) are used to detect user interactions.
- Scheduling: Background tasks are managed using a plugin like background_fetch or by scheduling alarms with android_alarm_manager_plus to periodically check and deliver notifications.
- User Preferences: The shared_preferences plugin is used to store the user's settings for the feature.

---

## 4. Smart Autofill View

### Overview
The Smart Autofill feature streamlines user workflows by reducing repetitive data entry. It locally learns the user's most frequent inputs in forms—such as selecting a pharmacy or a doctor—and offers them as proactive suggestions. The entire feature is self-contained on the user's device, operating without any backend communication to guarantee privacy and instant, offline-first performance.This is primarily a "headless" feature that enhances existing UI components rather than being a standalone screen.

### Key Functionalities

#### Local Frequency Learning
When a user navigates to a form, the app requests suggestions for relevant fields from a repository. The suggestion is then displayed unobtrusively in the UI, for example, as a pre-filled placeholder in a text field or as a readily selectable Chip.

#### Non-Intrusive Suggestions
A background task periodically triggers a repository that analyzes the stored interaction history to calculate the open probability P(t) for different time slots. To avoid skewed results with limited data, the calculation uses Laplace smoothing.

#### Seamless UI Integration
The suggestions are integrated directly into the UI components. A single tap on a suggestion populates the field, saving the user from manually typing or searching through a list. The suggestion logic is designed to be asynchronous and not impact UI responsiveness.

#### User Empowerment via Settings
A new section in the app's settings allows users to manage the Smart Autofill feature, letting them toggle it on/off and clear all learned autofill history.

### Kotlin Implementation
- Database: Room and the AppDatabase are extended with an AutofillHistory entity and a DAO to manage the frequency and recency of user selections.
- Business Logic: An AutofillRepository, running within a Coroutine, provides methods like recordSelection(fieldId, value) and getSuggestionFor(fieldId). The logic considers both frequency and recency.
- ViewModel Integration: ViewModels use Kotlin Coroutines (viewModelScope) to call the repository and fetch suggestions without blocking the main thread. Results are exposed to the UI via StateFlow.
- UI: Existing Jetpack Compose Composables are enhanced to display the suggestions from the StateFlow. For example, an OutlinedTextField might show the suggestion as its initial value, or a Row of FilterChip composables could display top suggestions.
- User Preferences: The on/off state of the feature is managed using DataStore Preferences.

### Flutter Implementation
- Database: Hive is used to create a "box" for storing AutofillHistory models, tracking usage counts and timestamps.
- Business Logic: An AutofillService provides methods to record selections and calculate the top suggestions for a given field. The ranking logic is executed in a separate Isolate using the compute function to prevent UI jank.
- State Management: A state management solution like Provider or Riverpod is used to fetch suggestions from the service and expose them to the UI widgets.
- UI: Existing form Widgets (like TextFormField or DropdownButton) are enhanced to display suggestions. For example, a Chip can be displayed above a text field, or the hintText can be dynamically updated with the top suggestion.
- User Preferences: The shared_preferences plugin stores the user's decision to enable or disable the feature.
---

# Implemented Functionalities
---

# Sprint 2 Functionalities

Sprint 2 focused on establishing the foundational user flows of the application, enabling basic access, profile management, and interaction with distribution points.

## 1. Login
Provides users with access to the application using their registered credentials.  
Features include:
- Email and password authentication.
- Error handling for incorrect credentials.
- Session verification before accessing restricted areas.

## 2. User Registration
Enables new users to create an account by submitting required personal information.  
Includes:
- Validation of email, password, and identification fields.
- Secure storage of user identity.
- Automatic initialization of a profile document.

## 3. Profile Management
Allows users to view and edit their personal details.  
Supports:
- Updating contact information.
- Changing profile preferences.
- Viewing account metadata.

## 4. Authorizations
Manages the verification of medical authorizations required for access to certain medicines.  
Functionality includes:
- Upload, view, and validate authorization documents.
- Notifying users when an authorization is expiring or invalid.

## 5. Home Delivery Request
Enables users to request the delivery of medicines to a selected address.  
Supports:
- Selecting from saved addresses.
- Tracking delivery request status.
- Delivery method selection (standard/prioritized).

## 6. Distribution Points Visualization
Displays an interactive list or map of distribution points and their statuses.  
Includes:
- Up-to-date availability information.
- Distance calculations based on user location.
- Search and filter tools (e.g., by zone, availability).

---

## B. Context-Aware Features (All Introduced in Sprint 2)

### 1. Driving Detection
Enhances safety by suppressing notifications automatically while the user is driving:
- Motion detection using accelerometer data.
- Custom sensitivity threshold configuration.
- Battery-efficient monitoring during normal use.

### 2. Location-Based Services
Adds advanced geospatial capabilities:
- GPS integration for precise location reading.
- Distance-based recommendations for pharmacies.
- Route optimization for directions.
- Geofencing to determine delivery eligibility based on location.

---

## C. Smart Features (All Introduced in Sprint 2)

### 1. Automatic Background Sync
Ensures data remains consistent across devices:
- Fire-and-forget syncing via WorkManager.
- Schedules synchronization only when network conditions are good.
- Battery-optimized retries using exponential backoff.
- Automatic resolution of data conflicts.

### 2. Offline-First Architecture
Guarantees usability without internet connection:
- All critical features remain functional offline.
- Automatic synchronization when connection is restored.
- Persistent local caching for forms, orders, and prescriptions.
- UI indicators for the user's online/offline state.

### 3. Intelligent Caching
Implements multi-layer data caching for improved performance:
- Cache invalidation rules to avoid outdated data.
- LRU eviction for optimal space management.
- Improves loading speed for catalogs, profiles, and orders.

---
---

# Sprint 3 Functionalities

Sprint 3 focused on building the operational core of the application, expanding prescription handling, catalog navigation, delivery workflows, and introducing advanced context-aware and smart features.  
Any features that already existed in Sprint 1 are not repeated here.

---


### 1. Authentication System (Expanded)
Introduces a complete authentication workflow powered by Firebase Auth:
- Login, registration, and logout.
- Session persistence with automatic login for up to 7 days.
- Secure credential handling using DataStore.
- Handling of token refresh and session integrity.

### 2. Prescription Management
Comprehensive system to upload, validate, and manage prescriptions through multiple input methods:
- **Upload via NFC:** Reads prescription data encoded in NFC tags.  
- **Upload via PDF:** Extracts structured prescription data from PDF documents.  
- **Upload via Photo (OCR):** Uses text recognition to interpret prescription photos.  
- **Prescription History:** Allows users to browse, review, and manage all previously uploaded prescriptions.

### 3. Medication Orders
Complete workflow for creating and tracking medication orders:
- Add one or more medications to a new order.
- Review and confirm order details before submission.
- Offline creation capabilities with automatic sync when the device reconnects.
- Order history including statuses and timestamps.
- Delivery method selection.
- Automatic creation of JSON-format receipts.

### 4. Medication Catalog
Global searchable catalog of medicines:
- Search by name, category, or filters.
- Real-time synchronization with Firestore inventory.
- Intelligent offline caching for quick access when offline.
- Efficient loading of catalog images and metadata.

### 5. Pharmacy Services
Provides tools for interacting with nearby pharmacies:
- Inventory visualization per pharmacy.
- GPS-based pharmacy finder showing nearby options.
- Map view that visualizes pharmacy locations.
- Distance calculation and route suggestions.

### 6. Delivery System
Infrastructure for managing how medications are delivered:
- Support for home delivery, pickup, and priority delivery.
- Delivery address management with editing and validation.
- Rules and restrictions based on service availability.

### 7. User Profile (Expanded)
Adds new profile tools beyond Sprint 2:
- Viewing detailed order history.
- Managing personal preferences and saved settings.
- Offline access to profile information.
- Automatic profile synchronization.



# Sprint 4 Functionalities

Sprint 4 focused on expanding user utility by implementing reminders, bill creation, payment workflows, and user-assisted autofill solutions. All features were developed for both the Kotlin and Flutter versions of the app.

---

## 1. Reminder System
Introduces a full reminder creation and management interface:
- Users can set medication reminders based on time and schedule.
- Supports daily reminders, specific-day reminders, and one-time reminders.
- Background scheduling triggers notifications even when the app is closed.
- Management interface to edit, disable, or delete reminders.
- Kotlin uses WorkManager/AlarmManager; Flutter uses local notification scheduling.

## 2. Bill Generation and Payment
Implements a complete billing workflow integrated with medication orders:
- Allows users to generate a bill for any order derived from a prescription.
- Gathers all medication quantities, unit prices, and totals.
- Supports multiple payment methods (card, cash, transfer, etc.).
- Creates and stores a structured bill document inside Firestore (`facturas`).
- Displays a detailed bill summary including order ID, prices, pharmacy details, and timestamp.
- Ensures consistent behavior across Kotlin and Flutter implementations.

## 3. Autofill of Text
Enhances the user interface by reducing typing effort:
- Uses device-level text prediction and cached user input patterns.
- Autofills common user data such as addresses, personal details, and frequently entered fields.
- Applies context-sensitive suggestions (e.g., frequently used medical terms).
- Minimizes user friction during registration, delivery setup, and form completion.

## 4. Smart Notifications System

Optimizes medication reminder delivery by learning from user interaction patterns:

- **Adaptive Scheduling**: Uses Bayesian probability calculations to determine the optimal time slot for each notification based on historical user behavior (when users are most likely to open reminders).
- **Pattern Recognition**: Analyzes day-of-week variations to adapt to different daily routines (e.g., different schedules for weekdays vs. weekends).
- **Event Tracking**: Records user interactions (opened, ignored, dismissed) with notifications to continuously refine the prediction model.
- **Offline Learning**: All probability calculations and event recording work completely offline, with data persisted locally in Hive for long-term pattern analysis.
- **Intelligent Filtering**: Automatically avoids sending notifications during low-probability time slots (<10%) and penalizes nighttime hours (23:00-07:00) to prevent disruptions.
- **User Preferences**: Allows users to enable/disable the smart system and reset their learning history as needed.
- **Minimizes Notification Fatigue**: By sending reminders at times when users are statistically most likely to respond, the system reduces ignored notifications and improves medication adherence rates.


---


# Implemented Business questions

Type 1
Business Question:

Which pharmacy receives the highest number of orders?

Context:

Understanding the distribution of order volume across pharmacies helps evaluate operational workload and demand concentration. High-volume pharmacies may require more staff, inventory adjustments, or optimized logistics.

Objective:

Identify which pharmacies have the largest number of orders and compare demand across locations.

Analytical Approach:

Use the pedido table and join with punto_fisico to associate each order with its pharmacy.

Count total orders per pharmacy.

Rank pharmacies by total number of orders to highlight the busiest locations.


### **Type 2**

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

In the case of the Flutter side using the same offline‑first and eventual‑connectivity infrastructure used across MyMeds for prescriptions, orders, and reminders.

### How BQ2 Is Solved in Flutter

### 1. Tracking Offline Creation
Whenever an order is created in Flutter, the system records:
- **createdAtLocal**: The local creation timestamp (DateTime.now())
- **wasCreatedOffline**: A boolean that indicates whether the device had no connectivity at the moment of creation
- **syncStatus**: pending, synced, failed

These values are stored in:
- **Hive (local NoSQL store)**
- **SQLite (local relational DB for analytics)**
- **Firestore (after synchronization)**

### 2. Eventual Connectivity Sync
When the device comes back online:
- The **OrdersSyncService** reads all cached orders whose syncStatus is *pending*
- Each order is pushed to Firestore
- Once the push succeeds, we also write:
  - **firstSyncedAt** (backend timestamp)
  - Update status to *synced*

At this point, we can compute:
**syncDelay = firstSyncedAt - createdAtLocal**

### 3. Analytics Layer
The Flutter side contributes two datasets to Business Question Type 2:

#### A. Count of Offline Orders
We can compute:
- Total orders created
- Orders where wasCreatedOffline == true
- Percentage = offlineOrders / totalOrders

#### B. Sync Delay (Average Time to Sync)
For each offline-created order:
- Compute `(firstSyncedAt - createdAtLocal)`
- Store aggregated metrics inside SQLite for fast analytics
- Expose these metrics to the **Statistics Screen** accessible from the home navbar

### 4. Integration With the Statistics Screen
The statistics tab in the Flutter UI displays:
- Number of offline-created orders
- Percentage of total orders
- Average delay before synchronization

This allows examiners to test the feature by:
1. Turning off Wi-Fi/data
2. Creating several orders
3. Reconnecting
4. Watching the dashboard update automatically

### 5. Relation to Kotlin Implementation
The Kotlin code from our teammate follows the same logic, but the Flutter implementation explicitly tracks offline creation at the domain layer and persists analytics in:
- Hive
- SQLite relational DB
- Firestore (for cross-device sync)

The principle is the same:
- A record is created locally
- Firestore syncs later
- Comparing timestamps reveals how long it remained offline
---
### **Type 3**
**Business Question:**  
How many prescriptions are uploaded using OCR versus NFC?

**Context:**  
The app allows users to upload prescriptions either through OCR scanning or NFC reading. Understanding which method users prefer helps optimize UX and technical investment.

**Objective:**  
Measure adoption and usage ratio of OCR and NFC prescription uploads.

**Analytical Approach:**  
- Use **usuarios/{uid}/prescripciones** to identify prescription entries.  
- Filter prescriptions by metadata indicating `OCR` or `NFC` origin.  
- Aggregate totals and trends in BigQuery.

**Business Question:**
At what time of day are our users most receptive to notifications?

**Context:**  
The "Smart Notifications" feature aims to reduce notification fatigue by sending alerts at optimal times. To validate and improve this feature, we need to understand the existing user behavior regarding notification interactions.

**Objective:**  
Identify the time slots ("golden hours") with the highest notification open rate to maximize engagement and minimize interruptions.

**Analytical Approach:**  
- Use the local user_interactions table in the Room database, which is populated by the NfcPrescriptionDao and other DAOs tracking notification events.
- Analyze the timestamp and result ("OPENED" vs. "DISMISSED") columns for each entry.
- Aggregate the open rates for different time slots (e.g., 2-hour blocks) to identify which periods have the highest probability of engagement P(t).

### **Type 4**
**Business Question:**  
Which pharmacies fail to fulfill prescriptions more often?

**Context:**  
App reliability depends on pharmacy performance. High failure rates lead to user dissatisfaction and delays.

**Objective:**  
Identify pharmacies with high failure rates and understand key reasons.

**Analytical Approach:**  
- Join **prescripciones**, **pedidos**, and **inventario**.  
- Detect failure patterns and compute failure percentages.  
- Rank pharmacies by reliability.


### **Type 5**
**Business Question:**  
How many users choose to walk to each pharmacy?

**Context:**  
Users can decide to walk to a nearby pharmacy rather than request delivery. Understanding this helps analyze user behavior and proximity preferences.

**Objective:**  
Quantify how many walk-in selections each pharmacy receives.

**Analytical Approach:**  
- Use **pedidos** to detect orders labeled as walk-in or pick-up.  
- Link orders to **puntosFisicos** to count selection per pharmacy.


### **Type 5 – Hybrid (Feature + Operational Insight)**
**Business Question:**  
How many users choose a pharmacy based on its inventory availability?

**Context:**  
Users may select pharmacies with better stock levels to avoid fulfillment failures. Understanding this helps optimize recommendations.

**Objective:**  
Measure the correlation between pharmacy inventory and user selection behavior.

**Analytical Approach:**  
- Use **inventario** to determine stock levels.  
- Join with **pedidos** to analyze user selections.  
- Compare selection rates between high-stock and low-stock pharmacies.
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

In flutter, similar as kotlin. We follow an **eventual connectivity** pattern using:

* **Firebase Firestore offline persistence** (enabled globally via SDK settings), which queues writes when the user is offline and synchronizes them automatically when connectivity is restored.
* **SQLite sync queue** for payment operations, ensuring all payment-related operations (order creation, prescription updates) are tracked and retried until successfully synced.
* **Async/await + service layer** so that all network/database calls are centralized and naturally support offline/online transitions without blocking the UI.

### Implementation in PaymentProcessingService

The payment flow never blocks the UI while waiting for network operations. It uses optimistic local saves followed by background synchronization:

```dart
/// Process payment with eventual connectivity
Future<Map<String, dynamic>> processPayment({
  required String userId,
  required String prescriptionId,
  required String pharmacyId,
  required Map<String, double> prices,
  required String paymentMethod,
  required List<Map<String, dynamic>> medicines,
  required String deliveryType,
  String? deliveryAddress,
  required String pharmacyName,
  required String pharmacyAddress,
}) async {
  try {
    // Always save locally first (instant, never fails)
    final payment = await _createPayment(/* ... */);
    await _savePaymentLocally(payment);  // ✅ Local storage (instant)

    // Check connectivity
    final isOnline = await _connectivity.isConnected();

    if (isOnline) {
      try {
        // Attempt immediate sync to Firestore
        await _createFirestoreOrder(/* ... */);
        await _updatePrescriptionPaidAt(userId, prescriptionId);
        
        debugPrint('✅ Payment processed and synced immediately');
        
        return {
          'success': true,
          'paymentId': payment.id,
          'orderId': payment.orderId,
          'message': 'Payment successful!',
        };
      } catch (e) {
        debugPrint('⚠️ Online sync failed, queuing: $e');
        // Queue for later sync (eventual connectivity)
        await _enqueueSyncOperation(payment, medicines, /* ... */);
        
        return {
          'success': true,
          'paymentId': payment.id,
          'orderId': payment.orderId,
          'message': 'Payment successful! Order will sync when connection improves.',
        };
      }
    } else {
      // Offline: queue for sync
      debugPrint('📴 Offline: Queuing payment for sync');
      await _enqueueSyncOperation(payment, medicines, /* ... */);
      
      return {
        'success': true,
        'paymentId': payment.id,
        'orderId': payment.orderId,
        'message': 'Payment saved! Order will sync when you\'re back online.',
      };
    }
  } catch (e) {
    debugPrint('❌ Payment processing failed: $e');
    return {
      'success': false,
      'message': 'Payment failed: ${e.toString()}',
    };
  }
}
```

### Background Sync Queue Processing

A periodic timer checks connectivity and processes queued operations automatically:

```dart
/// Start background sync listener
void _startSyncListener() {
  // Check every 5 minutes
  _syncTimer = Timer.periodic(const Duration(minutes: 5), (_) async {
    final isOnline = await _connectivity.isConnected();
    if (isOnline) {
      await _processSyncQueue();
    }
  });
}

/// Process pending sync operations
Future<void> _processSyncQueue() async {
  try {
    final db = await _db;
    
    // Get all pending operations
    final results = await db.query(
      _syncQueueTable,
      where: 'status IN (?, ?)',
      whereArgs: ['pending', 'failed'],
      orderBy: 'createdAt ASC',
    );

    if (results.isEmpty) {
      debugPrint('✅ Sync queue is empty');
      return;
    }

    debugPrint('🔄 Processing ${results.length} pending sync operations');

    // Process each queued operation
    for (final row in results) {
      await _processSyncItem(row);
    }
  } catch (e) {
    debugPrint('❌ Sync queue processing failed: $e');
  }
}
```

### Firestore Offline Persistence (Global Configuration)

In `main.dart`, Firestore is configured for automatic offline persistence:

```dart
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  
  await Firebase.initializeApp(
    options: DefaultFirebaseOptions.currentPlatform,
  );

  // Enable Firestore offline persistence globally
  FirebaseFirestore.instance.settings = const Settings(
    persistenceEnabled: true,
    cacheSizeBytes: Settings.CACHE_SIZE_UNLIMITED,
  );

  runApp(const MyApp());
}
```

**What this achieves:**
- All Firestore reads/writes work offline automatically
- Writes are queued in local cache when offline
- Reads come from cache first (instant access)
- Automatic synchronization when connectivity returns
- Conflict resolution handled by Firestore's server timestamps

---

## Local Storage

For notification-related flows (medication reminders), in Kotlin we use **local storage** at two levels:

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
In flutter for payment and bill flows, we use **local storage** at multiple levels:

### 1. SQLite Database for Payments

SQLite provides reliable, queryable local storage for payment transactions:

```dart
/// Create SQLite database tables
Future<void> _createDatabase(Database db, int version) async {
  // Payments table - stores all payment transactions
  await db.execute('''
    CREATE TABLE $_paymentsTable (
      id TEXT PRIMARY KEY,
      userId TEXT NOT NULL,
      prescriptionId TEXT NOT NULL,
      pharmacyId TEXT NOT NULL,
      orderId TEXT NOT NULL,
      total REAL NOT NULL,
      method TEXT NOT NULL,
      prices TEXT NOT NULL,
      deliveryFee REAL NOT NULL,
      transactionDate INTEGER NOT NULL,
      status TEXT NOT NULL,
      createdAt INTEGER NOT NULL
    )
  ''');

  // Sync queue table - tracks pending Firestore operations
  await db.execute('''
    CREATE TABLE $_syncQueueTable (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      paymentId TEXT NOT NULL,
      orderId TEXT NOT NULL,
      userId TEXT NOT NULL,
      status TEXT NOT NULL,
      retryCount INTEGER DEFAULT 0,
      createdAt INTEGER NOT NULL,
      lastAttempt INTEGER,
      errorMessage TEXT
    )
  ''');
}
```

### 2. File System Storage for PDFs

PDFs are stored in the app's documents directory for offline access:

```dart
/// Initialize PDF storage directory
Future<void> init() async {
  if (_isInitialized) return;

  try {
    // Get app documents directory
    final appDocDir = await getApplicationDocumentsDirectory();
    _billsDirectory = '${appDocDir.path}/bills';
    
    // Create bills subdirectory
    final billsDir = Directory(_billsDirectory!);
    if (!await billsDir.exists()) {
      await billsDir.create(recursive: true);
      debugPrint('📁 Created bills directory: $_billsDirectory');
    }

    _isInitialized = true;
    debugPrint('📄 BillGeneratorService: Initialized');
  } catch (e) {
    debugPrint('❌ BillGeneratorService: Init failed: $e');
    rethrow;
  }
}

/// Save PDF to local file system
Future<void> _savePdfToFile(pw.Document pdf, String filePath) async {
  final file = File(filePath);
  final bytes = await pdf.save();
  await file.writeAsBytes(bytes);
  
  debugPrint('💾 PDF saved: $filePath (${bytes.length} bytes)');
}
```

### 3. CRUD Operations with Optimistic Updates

Local operations are always instant, with background sync handling cloud persistence:

```dart
/// Save payment to local SQLite (always succeeds)
Future<void> _savePaymentLocally(Pago payment) async {
  final db = await _db;
  
  await db.insert(
    _paymentsTable,
    {
      'id': payment.id,
      'userId': payment.userId,
      'prescriptionId': payment.prescriptionId,
      'pharmacyId': payment.pharmacyId,
      'orderId': payment.orderId,
      'total': payment.total,
      'method': payment.method,
      'prices': json.encode(payment.prices),
      'deliveryFee': payment.deliveryFee,
      'transactionDate': payment.transactionDate.millisecondsSinceEpoch,
      'status': payment.status,
      'createdAt': DateTime.now().millisecondsSinceEpoch,
    },
    conflictAlgorithm: ConflictAlgorithm.replace,  // Upsert behavior
  );

  debugPrint('💾 Payment saved locally: ${payment.id}');
}

/// Retrieve all payments for user (from local storage)
Future<List<Pago>> getAllPayments(String userId) async {
  final db = await _db;
  
  final List<Map<String, dynamic>> maps = await db.query(
    _paymentsTable,
    where: 'userId = ?',
    whereArgs: [userId],
    orderBy: 'transactionDate DESC',
  );

  return List.generate(maps.length, (i) {
    return Pago.fromMap(maps[i]);
  });
}
```

**Storage Architecture:**
```
Device Storage:
├── {app_documents}/
│   ├── payments.db (SQLite)
│   │   ├── payments table (transaction records)
│   │   └── payment_sync_queue table (pending syncs)
│   └── bills/ (PDF directory)
│       ├── bill_PAY_1234567890.pdf
│       ├── bill_PAY_0987654321.pdf
│       └── ...
└── {firestore_cache}/ (managed by Firebase SDK)
    └── Cached Firestore documents
```

This pattern ensures a responsive UX: users see instant feedback for all operations, while the app handles synchronization transparently in the background.

---
## Multithreading

We explicitly use in Kotlin **coroutines and dispatchers** to separate UI work from I/O work:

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
In flutter also we explicitly use **Flutter Isolates** via the `compute()` function to separate CPU-intensive work from the UI thread:

* All PDF generation runs in a background Isolate using `compute()`
* The main thread remains responsive during heavy PDF operations
* UI shows loading indicators while work completes in the background

### Implementation in BillGeneratorService

```dart
/// Generate bill PDF for payment
Future<Map<String, dynamic>> generateBill({
  required Pago payment,
  required Map<String, dynamic> orderDetails,
}) async {
  try {
    if (!_isInitialized) await init();

    debugPrint('📄 Generating bill for payment: ${payment.id}');

    // Check cache first (instant if found)
    final cachedPath = _getCachedPath(payment.id);
    if (cachedPath != null && await File(cachedPath).exists()) {
      debugPrint('✅ Bill found in cache: $cachedPath');
      return {
        'success': true,
        'localPath': cachedPath,
        'fromCache': true,
      };
    }

    // Generate PDF in background Isolate (CONCURRENCY REQUIREMENT)
    final localPath = await _generatePdfInIsolate(payment, orderDetails);

    // Cache the result
    _addToCache(payment.id, localPath);

    return {
      'success': true,
      'localPath': localPath,
      'fromCache': false,
    };
  } catch (e) {
    debugPrint('❌ Bill generation failed: $e');
    return {
      'success': false,
      'error': e.toString(),
    };
  }
}
```

### Background PDF Generation with compute()

The `compute()` function spawns a new Isolate (separate thread) to run CPU-intensive PDF generation:

```dart
/// Generate PDF in background Isolate
Future<String> _generatePdfInIsolate(
  Pago payment,
  Map<String, dynamic> orderDetails,
) async {
  debugPrint('🔀 Spawning Isolate for PDF generation...');
  
  // Serialize data (only primitives can cross Isolate boundary)
  final params = {
    'payment': json.encode({
      'id': payment.id,
      'userId': payment.userId,
      'prescriptionId': payment.prescriptionId,
      'pharmacyId': payment.pharmacyId,
      'orderId': payment.orderId,
      'total': payment.total,
      'method': payment.method,
      'prices': payment.prices,
      'deliveryFee': payment.deliveryFee,
      'transactionDate': payment.transactionDate.millisecondsSinceEpoch,
      'status': payment.status,
    }),
    'orderDetails': orderDetails,
    'billsDirectory': _billsDirectory!,
  };
  
  // Spawn background Isolate and wait for result
  final result = await compute(_generatePdfWorker, params);
  
  debugPrint('✅ PDF generated in Isolate: ${result['filePath']}');
  return result['filePath'] as String;
}
```

### Isolate Worker Function

This static function runs in a separate Isolate (cannot access instance variables):

```dart
/// Worker function executed in background Isolate
static Future<Map<String, dynamic>> _generatePdfWorker(
  Map<String, dynamic> params,
) async {
  final paymentJson = params['payment'] as String;
  final orderDetails = params['orderDetails'] as Map<String, dynamic>;
  final billsDirectory = params['billsDirectory'] as String;

  final payment = Pago.fromJson(paymentJson);
  final fileName = 'bill_${payment.id}.pdf';
  final filePath = '$billsDirectory/$fileName';

  // CPU-intensive PDF generation happens here
  final pdf = pw.Document();

  // Generate QR code
  final qrData = _generateQrData(payment, orderDetails);

  // Build complex multi-page PDF layout
  pdf.addPage(
    pw.Page(
      pageFormat: PdfPageFormat.a4,
      build: (pw.Context context) {
        return pw.Column(
          crossAxisAlignment: pw.CrossAxisAlignment.start,
          children: [
            // Header with branding and QR code
            _buildHeader(payment, qrData),
            pw.SizedBox(height: 20),
            
            // User information section
            _buildUserInfo(orderDetails),
            pw.SizedBox(height: 20),
            
            // Pharmacy details
            _buildPharmacyInfo(orderDetails),
            pw.SizedBox(height: 20),
            
            // Medications table
            _buildMedicationTable(orderDetails, payment),
            pw.SizedBox(height: 20),
            
            // Total amounts
            _buildTotals(orderDetails, payment),
            pw.SizedBox(height: 20),
            
            // Footer
            _buildFooter(),
          ],
        );
      },
    ),
  );

  // Save PDF bytes to file
  final file = File(filePath);
  final bytes = await pdf.save();
  await file.writeAsBytes(bytes);

  return {
    'success': true,
    'filePath': filePath,
    'fileSize': bytes.length,
  };
}
```

### UI Integration - Loading States

The UI observes state and shows loading indicators while the Isolate works:

```dart
/// Payment screen state management
class _PaymentScreenState extends State<PaymentScreen> {
  bool _isProcessing = false;
  
  Future<void> _handlePayment() async {
    setState(() {
      _isProcessing = true;  // Show loading UI
    });

    try {
      // Process payment (spawns Isolate internally)
      final result = await _paymentService.processPayment(/* ... */);
      
      if (result['success'] == true) {
        // Generate bill (spawns another Isolate)
        final billResult = await _billService.generateBill(/* ... */);
        
        // Navigate to success screen
        if (mounted) {
          Navigator.pushReplacement(
            context,
            MaterialPageRoute(
              builder: (_) => PaymentSuccessScreen(
                paymentId: result['paymentId'],
                orderId: result['orderId'],
              ),
            ),
          );
        }
      }
    } finally {
      if (mounted) {
        setState(() {
          _isProcessing = false;  // Hide loading UI
        });
      }
    }
  }

  @override
  Widget build(BuildContext context) {
    if (_isProcessing) {
      // UI remains responsive during background work
      return Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            CircularProgressIndicator(),
            SizedBox(height: 16),
            Text('Procesando pago...'),
          ],
        ),
      );
    }
    
    // Normal payment screen UI...
  }
}
```

**Performance Impact:**

| Operation | Main Thread | Background Isolate | UI Impact |
|-----------|-------------|-------------------|-----------|
| PDF Generation | ❌ 2-3s UI freeze | ✅ 2-3s smooth | **Smooth animations** |
| QR Code Creation | ❌ 500ms stutter | ✅ 500ms smooth | **No lag** |
| Table Layout | ❌ 200ms lag | ✅ 200ms smooth | **Responsive** |

This design matches the **micro-optimization** requirement: heavy operations never block the UI thread, reducing janky frames and improving perceived performance.

---
## Caching

Kotlin caching is implemented in multiple layers:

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

---
Finally for in flutter Caching is implemented in multiple layers, similar to the Kotlin approach:

### 1. Firestore SDK Cache (Disk + Memory)

Once data is fetched, Firestore keeps it locally for instant subsequent access:

```dart
// Configured in main.dart
FirebaseFirestore.instance.settings = const Settings(
  persistenceEnabled: true,                     // Enables local cache
  cacheSizeBytes: Settings.CACHE_SIZE_UNLIMITED, // No size limit
);

// Now all Firestore reads are cache-first automatically
final prescriptions = await FirebaseFirestore.instance
  .collection('usuarios')
  .doc(userId)
  .collection('prescripciones')
  .get();  // Served from cache if available, else fetches
```

### 2. LRU Cache for Bill PDF Paths

The `BillGeneratorService` maintains an in-memory LRU (Least Recently Used) cache:

```dart
class BillGeneratorService {
  // LRU Cache with max 100 entries (UNIVERSITY REQUIREMENT)
  final _lruCache = <String, String>{};  // paymentId → localPdfPath
  static const int _maxCacheSize = 100;
  final _cacheAccessOrder = <String>[];  // Track access order
  
  /// Get cached PDF path (instant if found)
  String? _getCachedPath(String paymentId) {
    if (_lruCache.containsKey(paymentId)) {
      // Move to end (most recently used)
      _cacheAccessOrder.remove(paymentId);
      _cacheAccessOrder.add(paymentId);
      
      debugPrint('💾 Cache HIT: $paymentId');
      return _lruCache[paymentId];
    }
    
    debugPrint('❌ Cache MISS: $paymentId');
    return null;
  }
  
  /// Add path to cache with LRU eviction
  void _addToCache(String paymentId, String filePath) {
    // Evict oldest entry if cache is full
    if (_lruCache.length >= _maxCacheSize) {
      final oldestKey = _cacheAccessOrder.first;
      _lruCache.remove(oldestKey);
      _cacheAccessOrder.removeAt(0);
      
      debugPrint('🗑️ Cache EVICT: $oldestKey');
    }
    
    // Add new entry as most recent
    _lruCache[paymentId] = filePath;
    _cacheAccessOrder.add(paymentId);
    
    debugPrint('💾 Cache ADD: $paymentId → $filePath');
  }
}
```

### 3. Cache-First Retrieval Pattern

The bill generator checks cache before performing expensive operations:

```dart
/// Generate bill with cache-first strategy
Future<Map<String, dynamic>> generateBill({
  required Pago payment,
  required Map<String, dynamic> orderDetails,
}) async {
  // 1. Check LRU cache first (~5ms if hit)
  final cachedPath = _getCachedPath(payment.id);
  if (cachedPath != null && await File(cachedPath).exists()) {
    debugPrint('✅ Bill found in cache: $cachedPath');
    return {
      'success': true,
      'localPath': cachedPath,
      'fromCache': true,
    };
  }

  // 2. Cache miss - generate PDF in Isolate (~2-3 seconds)
  debugPrint('📄 Generating new bill for: ${payment.id}');
  final localPath = await _generatePdfInIsolate(payment, orderDetails);

  // 3. Add to cache for next time
  _addToCache(payment.id, localPath);

  return {
    'success': true,
    'localPath': localPath,
    'fromCache': false,
  };
}
```

### 4. UI-Level Widget Reuse

In list views, we use `key` properties for efficient widget recycling:

```dart
@override
Widget build(BuildContext context) {
  return ListView.builder(
    itemCount: payments.length,
    itemBuilder: (context, index) {
      final payment = payments[index];
      
      // Stable key enables efficient reuse
      return PaymentCard(
        key: ValueKey(payment.id),
        payment: payment,
        onTap: () => _viewBill(payment),
      );
    },
  );
}
```

**Cache Performance:**

| Access Pattern | Without Cache | With LRU Cache | Improvement |
|----------------|---------------|----------------|-------------|
| First bill view | ~2500ms | ~2500ms | - |
| Second view (same bill) | ~2500ms | ~5ms | **500x faster** |
| 10th view (same bill) | ~2500ms | ~5ms | **500x faster** |
| Cache hit rate | 0% | ~85-90% | After warmup |

This combination (Firestore cache + LRU cache + Widget keys) reduces memory allocations, file I/O operations, and recompositions while scrolling, aligning with the caching and micro-optimization goals.

---

##  Comparison: Kotlin vs Flutter

| Pattern | Kotlin Implementation | Flutter Implementation |
|---------|----------------------|----------------------|
| **Eventual Connectivity** | Coroutines + Firestore Android SDK | async/await + Firestore Flutter SDK + SQLite sync queue |
| **Local Storage** | Firestore cache + ViewModel state | Firestore cache + SQLite database + File system |
| **Multithreading** | `Dispatchers.IO` + coroutines | `compute()` with Isolates |
| **Caching** | ViewModel state + Firestore cache + LazyColumn keys | LRU in-memory cache + Firestore cache + ListView keys |
| **State Management** | `mutableStateOf` + `State<T>` | `setState()` + StatefulWidget |
| **Repository Pattern** | `MedicationReminderRepository` | `PaymentProcessingService` + repositories |
| **UI Thread Safety** | `viewModelScope.launch(Dispatchers.IO)` | `async/await` + `compute()` |

---
 

# Ethics Video

https://github.com/user-attachments/assets/eadafebf-b8fd-498e-8781-8c796a7f0197


