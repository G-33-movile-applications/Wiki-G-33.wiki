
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

#### 5.1 Register

Scenario: Tap Registrar; network drops before request.

Strategy

Persist the form as a draft in Room (signup_drafts).

Banner/toast: “Guardando tu registro… podrás reintentar cuando haya internet.”

On reopen: prefill from draft. On success: delete draft. Idempotent by email.

Antipatterns

No feedback; advancing past server‑validation while offline; not persisting the form.

Data: all form fields, timestamps, form version.
Justification: prevents data loss; clear retry path.

#### 5.2 Login

Scenario: Login without connection.

Strategy

Keep last authenticated session (Encrypted DataStore + user_snapshots).

If session exists → limited offline mode (read‑only). Else, block with clear message.

Cerrar sesión wipes local session and tokens.

#### 5.3 Profile

Cache profile; render cached instantly if offline.

Live sections show requires connection placeholders.

When online, merge and clear “stale” markers.

#### 5.4 Home Dashboard

Render last known good state from Room + in‑memory LRU.

Pull‑to‑refresh and background retries with banners (Sin conexión, Reintentando…).

#### 5.5 Upload Prescription (PDF/Photo + OCR)

Save locally first (encrypted file + metadata status local_only|queued|processing|synced|failed).

Defer cloud OCR via PrescriptionUploadWorker when network is available.

UI badge: Pendiente de sincronizar with retry/cancel.

#### 5.6 Create Cart & Checkout (Order)

If offline, disable Confirmar; offer Guardar como borrador.

Persist order_drafts with idempotency key. OrderSyncWorker posts on reconnect.

Never capture payments offline; if capture later fails, mark payment_pending and notify.

#### 5.7 Delete Prescription (online‑only rule)

Block deletion without internet; explain inline. Allow local archive (soft‑hide) until server confirms hard delete.

#### 5.8 Pharmacy Catalog & Inventory

Cache last catalog per pharmacy with version; after TTL mark stale and show availability buckets (Low/Med/High) instead of exact counts. 


6. Recommendations for your project

Define which endpoints should follow this strategy: data lists, catalogs, user profile, etc.

Define which data should not be cached or should be accessible only online (for example login/registration data that requires backend verification).

Define maximum cache capacity (e.g., number of items, size in MB) and eviction policies (e.g., LRU).

Implement tests with offline/online state simulation to verify that the app behaves correctly.

Provide visual feedback to the user when in offline mode or using cached data, to avoid confusion.

Monitor metrics: failure rate due to connectivity, percentage of users using the app offline, time since last synchronization.

Document the strategy in the team so other developers know when to use cache, when to invalidate, etc.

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




