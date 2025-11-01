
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
Strategy (System stimuli and responses):

System detects network availability before attempting upload
Offline path:

Prescription data serialized to JSON (Gson) and saved to Room database as NfcPrescriptionEntity
WorkManager schedules background sync with network constraints
Visual feedback: "✅ Guardado localmente. Se sincronizará cuando haya conexión."


- Online path:
Direct upload to Firebase Firestore
Data cleared from local state after success


- Reconnection:
1. WorkManager automatically triggers NfcSyncWorker
2. Uploads all pending prescriptions
3. Removes successfully synced entries from Room database

- Caching and Retrieving Strategy:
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

- Possible Antipatterns:

1. Not informing users about local storage, causing confusion
2. Attempting upload without checking network status
3. Not cleaning up synced data, risking duplicate uploads
4. Blocking UI thread during network operations

### 5.2 Login and Session Management

Scenario: User tries to log in without connection or wants to maintain session across app restarts.
Strategy (System stimuli and responses):

Firebase Authentication handles credential validation (requires network)
Session persistence:

DataStore Preferences stores "Keep me signed in" flag
Last login timestamp enables auto-login for 7 days
Valid session + enabled preference = bypass login screen


- Offline handling:

1. If logged in: stored session allows app access (main screen loads cached data)
2. If not logged in + no network: "No connection. Please log in when the network is restored."
3. Logout clears session data completely



- Possible Antipatterns:

1. Generic connection errors without actionable guidance
2. App freezing on login screen without network
3. Not persisting session (repeated logins)
4. Plain-text credential storage in SharedPreferences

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

## Ethics Video 

https://github.com/user-attachments/assets/7297d4e2-7f78-44d9-baee-d31aaa882432




