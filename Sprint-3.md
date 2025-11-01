
# Flutter
- [Documentation](https://github.com/G-33-movile-applications/Wiki-G-33/wiki/Flutter-Documentation)

# Kotlin
- [Documentation](https://github.com/G-33-movile-applications/Wiki-G-33/wiki/Kotlin-Documentation)

# General Info 

## Eventual Connectivity Strategies
### Caching Strategy for the App  
### 1. Objective  
- Improve **resilience** against network disconnections: if there is no network, the app should still work with data previously loaded.  
- Improve **user experience**: avoid blank screens, infinite spinners, loss of information.  
- Optimize **network usage** and latency: leverage cached data when valid, refresh only when necessary.

### 2. Philosophy  
- *“On-network response → cache”*: every time the app makes a successful network request, store the result in the local cache.  
- *“Fallback to cache”*: if the network request fails (due to disconnection, timeout, etc.), the app retrieves the available data in the cache.  
- Define expiration/validity policies to avoid showing data that is too old without warning.  
- Maintain an “offline-first” layer for certain critical functionalities (for example, viewing recent data) and “deferred synchronization” for others (for example, submissions done offline that will attempt when network returns).

### 3. Scope / Typical Usage  
#### 3.1 Read-use cases  
- When loading the main screen (“home”), the app tries to make a request.  
  - If network OK: load the data, show to the user, and save it in cache.  
  - If fails or no network: retrieve from cache, show whatever is available, and indicate to the user that the data may be outdated.  
- When viewing user profile, history, notifications, etc: use the same flow.  
#### 3.2 Write-use cases or critical actions  
- If the user performs an action that requires network (e.g., submit review, book appointment, etc) but there is no connection:  
  - Save locally the pending action (in a “submission queue”).  
  - When reconnection is detected, process the queue and synchronize with the backend.  
- On registration or login, if there is no network, show clear warnings, and/or prevent advancing until reconnection, depending on the case.

### 4. Architecture / Technical Components  
#### 4.1 Local storage  
- Read cache: lightweight database or key-value storage, e.g., SQLite, Room (Android), Hive (Flutter).  
- Pending actions queue: persistent local storage for actions to be sent later.  
- Metadata: store timestamp of last fetch, sync status, etc.  

#### 4.2 Network request logic  
Pseudocode:

```text
func fetchData(endpoint) -> Data {
  if (networkAvailable()) {
    try {
      data = performNetworkRequest(endpoint)
      cache.save(endpoint, data, timestamp=now)
      return data
    } catch (error) {
      // network available but failed or another error
      if (cache.has(endpoint)) {
        return cache.get(endpoint)
      } else {
        throw error  // or handle “no data”
      }
    }
  } else {
    // no network
    if (cache.has(endpoint)) {
      return cache.get(endpoint)
    } else {
      throw NoNetworkError()
    }
  }
}
```
4.3 Expiration / validity policy

When caching, record timestampLastFetch.

When retrieving from cache with network available, evaluate if the data is “too old” (for example, older than X minutes/hours) and in that case force a network request or show a “data outdated” warning.

Optional: use “cache invalidation” for certain critical endpoints (for example, lists that change frequently).

4.4 Network detection / reconnection

Monitor changes in connectivity (WiFi, 4G/5G, offline).

When reconnection is detected after offline, attempt pending tasks:

Send queued offline-written actions.

Refresh cached data if appropriate.

4.5 Cache/network state UI

Show the user that they are “offline” or “viewing cached data” when applicable.

Use a “pull to refresh” UI so the user can force an update when the network returns.

Avoid indefinite spinners or blocking screens without explanation.

4.6 Implementation examples (taken from the sprints)

In one of the projects, for the “Home Page” screen: if there is no connection, it displays directly the cached data and enables “pull to refresh” to try again.

For another functionality (“notifications”): the data is cached the first time it is obtained with network, then displayed offline and when the network returns new notifications are synchronized.

Use of a storage queue for pending submissions (e.g., submit a review when connection is recovered).


### 5. Eventual Connectivity Scenarios

#### 5.1 Upload Prescription via NFC

Scenario: User scans an NFC tag containing prescription data but loses connection before upload to Firebase Firestore.

1) Strategy (System stimuli and responses):
* System detects network availability before attempting upload

2) Offline path:

* Prescription data serialized to JSON (Gson) and saved to Room database as NfcPrescriptionEntity
* WorkManager schedules background sync with network constraints
* Visual feedback: "✅ Guardado localmente. Se sincronizará cuando haya conexión."


3) Online path:
* Direct upload to Firebase Firestore
* Data cleared from local state after success


4) Reconnection:
*  WorkManager automatically triggers NfcSyncWorker
*  Uploads all pending prescriptions
*  Removes successfully synced entries from Room database

5) Caching and Retrieving Strategy:

 ``` // Check network first
if (isNetworkAvailable()) {
    saveToFirebase(currentUserId, dataToSave, onComplete)
} else {
    // Queue for later sync
    viewModelScope.launch(Dispatchers.IO) {
        val nfcDataJson = gson.toJson(dataToSave)
        val offlinePrescription = NfcPrescriptionEntity(
            userId = currentUserId,
            nfcDataJson = nfcDataJson
        )
        offlineNfcDao.insert(offlinePrescription)
        scheduleSync()  // WorkManager handles retry
    }
}
```

6) Possible Antipatterns:

*  Not informing users about local storage, causing confusion
*  Attempting upload without checking network status
*  Not cleaning up synced data, risking duplicate uploads
*  Blocking UI thread during network operations

### 5.2 Login and Session Management

Scenario: User tries to log in without connection or wants to maintain session across app restarts.

1) Strategy (System stimuli and responses):

* Firebase Authentication handles credential validation (requires network)

2)Session persistence:

* DataStore Preferences stores "Keep me signed in" flag
* Last login timestamp enables auto-login for 7 days
* Valid session + enabled preference = bypass login screen


3) Offline handling:

*  If logged in: stored session allows app access (main screen loads cached data)
*  If not logged in + no network: "No connection. Please log in when the network is restored."
*  Logout clears session data completely

4) Possible Antipatterns:

*  Generic connection errors without actionable guidance
*  App freezing on login screen without network
*  Not persisting session (repeated logins)
*  Plain-text credential storage in SharedPreferences

5) Caching and Retrieving Strategy:

```
// Session management implementation
suspend fun shouldAutoLogin(context: Context): Boolean {
    val prefs = context.dataStore.data.first()
    val keep = prefs[KEEP_SIGNED_IN] ?: false
    val ts = prefs[LAST_LOGIN_TS] ?: 0L
    if (!keep || ts == 0L) return false
    return (System.currentTimeMillis() - ts) <= DAYS_7_MS
}
```
### 5.3  Create and Manage Orders
Scenario: User creates medication order but loses connection before Firebase sync.

1) Strategy (System stimuli and responses):

*  Orders always created in local Room database first
*  Background sync attempts to upload to Firebase when network available
*  Orders track sync status with syncedToFirebase boolean flag
*  Receipt files generated locally in JSON format for all orders
*  Visual feedback shows order creation success even when offline
*  Pending sync indicator shows on order list items
*  Automatic retry logic attempts sync when connection restored

2) Possible Antipatterns:

*  Preventing order creation when offline, limiting functionality
*  Not providing clear indicators of sync status
* Losing order data if app closes before sync
*  Creating duplicate orders on retry without idempotency checks

3) Caching and Retrieving Strategy:

*  Room database serves as single source of truth for orders
* Orders created locally get unique local ID (auto-increment)
*  On successful Firebase sync, Firebase document ID stored as firebaseOrderId
*  Periodic sync checks filter orders where syncedToFirebase = false
*  Order items stored in separate table with foreign key relationship

4) Storage Type:
* Room Database for order data
* Local file system for receipts (JSON)

5) Stored Data:

a. OrderEntity:

 * orderId: Long (Primary key, auto-increment)
*  userId: String
*  orderDate: Long (timestamp)
*  deliveryType: String (HOME_DELIVERY, PICKUP, PRIORITY)
* deliveryAddress: String?
*  status: String
*  totalItems: Int
* notes: String?
*  syncedToFirebase: Boolean
*  firebaseOrderId: String?
*  createdAt: Long

b. OrderItemEntity:

 *  itemId: Long (Primary key, auto-increment)
*  orderId: Long (Foreign key)
*  medicationId: String
*  medicationName: String
*  doseMg: Int
*  quantity: Int

Justification: Offline-first architecture ensures users can always create orders regardless of connectivity. Two-tier storage (Room + Files) provides both structured querying and document archival. Receipt files serve as backup and can be shared or exported.

### 5.4 View Medications - Global Medication Cache
Scenario: User browses available medications without network connection.

1) Strategy (System stimuli and responses):

* Implements lazy loading with cache-aside pattern
* On first access, fetches medications from Firebase Firestore
* Stores complete medication list in Room database
* Subsequent accesses read from local cache first
* Background refresh updates cache when network available
* If network unavailable during refresh, continues using cached data
* Flow-based observation automatically updates UI when cache changes

2) Possible Antipatterns:

*  Always requiring network to view medications
*  Not providing feedback when showing stale data
*  Blocking UI while fetching from network
*  Not implementing proper error handling for network failures

3) Caching and Retrieving Strategy:
```
class GlobalMedicationRepository(
    private val firestore: FirebaseFirestore,
    private val globalMedicationDao: GlobalMedicationDao
) {
    // Flow from cache - instant access
    val allMedications: Flow<List<GlobalMedication>> = 
        globalMedicationDao.getAll()

    // Manual refresh from Firestore
    suspend fun refreshMedications() {
        try {
            val remoteMedications = firestore
                .collection("medicamentosGlobales")
                .get()
                .await()
                .toObjects(GlobalMedication::class.java)

            globalMedicationDao.insertAll(remoteMedications)
            Log.d(TAG, "Cache refreshed with ${remoteMedications.size} items")
        } catch (e: Exception) {
            // Continue using cached data on failure
            Log.e(TAG, "Failed to refresh cache: ${e.message}")
        }
    }
}
```

4) Stored Data (GlobalMedication Entity):

* id: String (Primary key, Firestore document ID)
* nombre: String (medication name)
* contenido: String
* descripcion: String
* Additional medication details fields

Justification: Provides fast, reliable access to medication catalog regardless of network status. Flow-based architecture enables reactive UI updates. Cache-aside pattern minimizes network usage while keeping data fresh.


6. Example folder / module structure
/data
  /local
    CacheManager.swift / CacheManager.kt / cache_manager.dart
    PendingActionsQueue.js
  /remote
    ApiService.swift / ApiService.kt / api_service.dart
  /repository
    UserRepository.swift / UserRepository.kt / user_repository.dart
/screens
  HomeScreen.dart / HomeActivity.kt
/utils
  NetworkChecker.kt / network_checker.dart

7. Full data flow

User opens screen → check connectivity.

If network available → send request to server.

Response received → show data + save in cache with timestamp.

If request fails → check cache:

If valid data exists → show cache + warning.

If no data → show error message / indicate no data.

If network not available → load directly from cache:

If data present → show it + indicate “you are offline / viewing stored data”.

If no data → show “no data due to lack of connection” screen.

When the user performs a write action (for example “submit review”):

If network available → send normally to server.

If network not available → store the action in the local queue with status “pending”.

When reconnection detected → process the pending queue: try to send. If success → remove from queue; if fails → keep or mark error. Also then, if appropriate, refresh main data from network and update cache.

8. Validation / Security Considerations

Ensure that cached data does not include sensitive information without encryption (for example tokens, credentials).

Define maximum time that it is safe to use cached data before requiring an update.

Handle synchronization conflicts properly: for example, if a pending action was done offline but when reconnecting the server state changed (slot already reserved, data modified). The user should be notified of the result.

Avoid memory leaks or unlimited growth of the cache or offline queue.

9. Team Check-list

 Identify endpoints suitable for caching.

 Define cache capacity and policies (expiration, LRU, etc).

 Implement connectivity detection module.

 Implement “on network response → cache” flow.

 Implement “fallback to cache” flow on network failure.

 Implement queue of pending actions for offline writes.

 Add UI to show offline state / cached data.

 Add metrics / logs for caching behavior.

 Test offline/online scenarios (registration, login, read, pending write).

 Document the strategy in the project wiki.

10. Conclusion

Adopting a consistent caching strategy will significantly improve the user experience when the network is unstable or absent, and will add robustness to your application. Make sure to adapt the details to your technology stack (native Android, Flutter, React Native, etc.), but the key principles — network request, storage, fallback, synchronization — remain the same.


## Bussines Questions

### Type 2 (Descriptive KPIs)

- How many medicines does a user request through the app?
- Source: orders + order_items.

- How long ago was the user’s last pickup/delivery claim?
- Source: orders.status=DELIVERED → now - deliveredAt.

### Type 3 (Behavioral splits)

- Demand split (delivery vs pickup) by city and hour‑of‑day; where would scheduling/options add value?
- Source: orders w/ deliveryType, city, createdAt hour bucket.

% of users who set at least one medication reminder.
Source: reminders grouped by userId.

### Type 4 (Trends / seasonality)

- What times of the month do most patients request refills?
- Source: refill_requests by day‑of‑month histogram.

- How many sessions attempt to add >20 medicines, and what is the average basket size of these sessions? Type 4
- ***Responsible:*** Castro

- Which pharmacies fulfill the highest % of items on first attempt?
- Source: order_items w/ fulfilledAt and attempt=1 flag.

### Type 5 (Elasticity / power‑user behavior)

- Price vs distance trade‑off and elasticity curve.
- Source: catalog_prices + geodistance snapshot at order time.

- How many sessions try to add >20 medicines; avg basket size of those sessions?
- Source: client events cart_add grouped by sessionId.

## Features Overview

a. Core Features

1) Authentication System

* Login, Register, Logout via Firebase Auth
* Session persistence with auto-login (7-day validity)
* Secure credential handling with DataStore


2) Prescription Management

* Upload via NFC: Scan NFC tags with prescription data
* Upload via PDF: Extract prescription from PDF documents
* Upload via Photo: OCR text extraction from images
* Prescription History: Browse and manage past prescriptions


3) Medication Orders

* Create orders with multiple medications
* Order history and tracking
* Offline order creation with automatic sync
* Receipt generation (JSON format)
* Multiple delivery options (Home, Pickup, Priority)


4) Medication Catalog

* Browse available medications from global database
* Search and filter functionality
* Offline access with intelligent caching
* Real-time inventory updates


5) Pharmacy Services

* Pharmacy inventory management
* Location-based pharmacy finder
* Map view with nearby pharmacies
* Distance and route calculation


5) Delivery System

* Multiple delivery types with user preferences
* Delivery address management
* Priority delivery options


6) User Profile

* View and edit profile information
* Order history access
* Offline profile viewing
* Session and preference management



b. Context-Aware Features

1) Driving Detection

* Accelerometer-based motion detection
* Automatic notification suppression during driving
* Configurable sensitivity thresholds
* Battery-efficient implementation


2) Location-Based Services

* GPS integration for pharmacy location
* Distance-based pharmacy recommendations
* Route optimization
* Geofencing for delivery zones



c. Smart Features

1) Automatic Background Sync

* WorkManager handles deferred uploads
* Network-aware scheduling (WiFi preferred)
* Battery-efficient retry logic with exponential backoff
* Automatic conflict resolution


2) Offline-First Architecture

* All critical features work without internet
* Automatic sync when connection restored
* User-friendly offline indicators throughout UI
* No data loss guarantee


3) Intelligent Caching

* Multi-layer caching strategy
*  Automatic cache invalidation
*  LRU eviction policies
*  Optimized for performance and storage

## Ethics Video 

https://github.com/user-attachments/assets/7297d4e2-7f78-44d9-baee-d31aaa882432




