# MyMeds - Sprint Technical Documentation

## Features List

### Juan Diego:
#### Sprint 2
#### Sprint 3

### Pablo:
#### Sprint 2
#### Sprint 3

### Santiago:
#### Sprint 2

1. **Analytics View**
2. **PDF upload**
3. **Dark Mode**

#### Sprint 3

1. **Settings View (Left Drawer from Home Screen)**

   Added a dedicated configuration screen accessible from the left side of the Home Screen.  
   This view contains the Data Saver Mode toggle and placeholders for future settings such as notifications and account info.

   - **Strategies covered:** Local Storage

2. **Settings View (Left Drawer from Home Screen)**

   Added a dedicated configuration screen accessible from the left side of the Home Screen.  
   This view contains the Data Saver Mode toggle and placeholders for future settings such as notifications and account info.

   - **Strategies covered:** Local Storage, Concurrency, Caching, Eventual Connectivity

3. **Eventual Connectivity & Map Cache Feedback**

   Improved the Home Screen to display clear messages about network status and cache availability:

   1. When the app starts with no internet connection → banner appears: *“No internet connection. Some features may be unavailable.”*
   2. In the map view, if no cached map data exists and there’s no internet → message appears: *“Connect to the internet to download the map for offline use.”*

   - **Strategies covered:** Eventual Connectivity, Caching

---

## Eventual Connectivity Solutions

### Solution #1

#### Offline-first Profile Updates and Post-offline Sync (Design and Behavior)

Explanation of how the app behaves when offline or on Data Saver Mode, and how it synchronizes user profile changes once connectivity or user settings allow it.

---

##### TL;DR

- If you’re **offline** or **Data Saver Mode** is **ON**, profile updates are saved locally (persistent cache) and the UI shows a “saved locally” message.  
- The **Profile screen** loads cached data first so the user always sees their latest changes.  
- When connectivity returns:
  - **On Wi-Fi:** pending changes sync automatically *(even if Data Saver is ON)*.  
  - **On Mobile data:** pending changes sync automatically **only if Data Saver is OFF**.  
- When **Data Saver is turned OFF**, a manual sync is triggered if there’s a connection.  
- Sync uses **retries with delay**; on success the cache is cleared and a success message is shown.

---

##### Architecture Overview

###### **ConnectivityService** (`connectivity_plus`)
- Emits `ConnectionType.wifi | .mobile | .none`
- Provides current status and a stream of changes

###### **SettingsService / SettingsProvider**
- Persists Data Saver Mode and other settings (`SharedPreferences`)
- `SettingsProvider` notifies `ProfileSyncService` when Data Saver toggles

###### **ProfileCacheService**
- Persists a single pending profile update across app restarts (`SharedPreferences`)
- JSON-safe serialization (handles Firebase `Timestamp` ↔ `DateTime`)

###### **UsuarioRepository**
- `updateWithDataSaverSupport` decides whether to upload now or cache:
  - Cache when **offline** OR **Data Saver is ON**
  - Upload immediately when allowed

###### **ProfileSyncService**
- Subscribes to connectivity changes
- Triggers sync on:
  - Wi-Fi available *(always)*
  - Mobile data available **AND** Data Saver **OFF**
  - Data Saver toggled **OFF** *(if connected)*
- Retries failed uploads with delay; clears cache on success  
- Emits sync events for logging/telemetry

###### **Profile UI (ProfilePage)**
- Loads cached user data first (if any), else fetches from Firestore  
- Shows Snackbars for “saved locally” vs “synced successfully”

---

##### Initialization (App Startup)

Order matters to ensure proper detection and auto-sync:

```dart
SettingsService.init()
ConnectivityService.init()
ProfileCacheService.init()
ProfileSyncService.init(onSyncEvent: …) ← subscribes to connectivity stream
SettingsProvider.init() ← loads persisted settings and wires Data Saver toggles
```

On startup, if Wi‑Fi is available and there’s a pending update, ProfileSyncService attempts a sync.

---

##### Conflict Handling

**Strategy:** last-write-wins.  
The most recent local update overwrites remote profile fields on sync.  
If you need field-level merges or versioning, extend the payload with a `lastUpdated` timestamp and implement conditional writes.

---

##### User Messages and UX

- When cached (offline or Data Saver ON): orange Snackbar *“Your changes have been saved locally and will be uploaded once Wi‑Fi is available or Data Saver Mode is disabled.”*
- When uploaded immediately: green Snackbar *“Profile updated successfully.”*
- After auto-sync: green Snackbar *“Your data has been synchronized successfully.”*

---

### Solution #2

### Solution #3

---

## Local Storage Solutions

### Solution #1

**Settings, cached domain data, and in-memory session state.**  
It is intended for quick reference and can be pasted into the repository docs.

---

#### Overview

- **Settings (persistent, lightweight):** `SharedPreferences` (key–value)  
- **Domain data cache (persistent, TTL-based):** `CacheService` (per-user keys, offline-first)  
- **Session state (in-memory, reactive):** `UserSession` (`ValueListenables` for current user/data)  
- **Network-aware background loading:** Connectivity-aware, isolate-based fetch with cache hydration

---

#### Layers

##### 1. Settings persistence (`SharedPreferences`)

- **Service:** `SettingsService` *(singleton)*  
- **Initialization:** Must call `init()` once at startup  
- **Data stored:**
  - `data_saver_mode_enabled`
  - `notifications_enabled`
  - `push_notifications_enabled`
  - `email_notifications_enabled`
  - `has_prompted_data_saver`
  - `last_mobile_data_prompt_time` (ISO-8601 string)
- **Used by:** `SettingsProvider` for reactive UI and toggles

Example:

```dart
static const String _data_saver_modeKey = 'data_saver_mode_enabled';

Future<void> init() async {
  _prefs = await SharedPreferences.getInstance();
}

bool getDataSaverMode() => _prefs.getBool(_data_saver_modeKey) ?? false;
```

##### 2. Network-aware background loading

- Connectivity: `ConnectivityService.checkConnectivity()` (hard check before fetch)
- Background work: `BackgroundLoader.loadUserDataConcurrent(...)` (isolate, concurrent fetch)
- Debounce: Prevent duplicate loads while `_isLoadingBackground == true`
- Optional manual refresh debounce: `_lastRefreshTime` (2s window)
- Offline behavior: Skip network, use cache, notify user on manual refresh attempts
- Tabs/UI: Uses `RefreshIndicator` and AppBar refresh button to trigger reload

Example:

```dart
if (!await connectivity.checkConnectivity()) {
  // offline → cache only
  return;
}

if (!forceRefresh && _hasLoadedFromCache && cacheService.isValid(cacheKey)) {
  // valid cache → skip fetch
  return;
}

final result = await BackgroundLoader...
```

##### 3. Data Saver Mode

- Toggle location: Settings drawer → “Modo Ahorro de Datos”  
- Persistence: `data_saver_mode_enabled` in `SharedPreferences`  
- Auto-detection: `DataSaverAutoDetector` can prompt to enable when on mobile data  
- Side effects:
  - When DISABLED (turned off): `CacheService.clear()` is called.  
  - When ENABLED (turned on): cache is **not** cleared.

Example:

```dart
Future<void> toggleDataSaverMode(bool value) async {
  _dataSaverModeEnabled = value;
  if (value) {
    // Note: no cache clear here (comment suggests it)
  } else {
    _cacheService.clear(); // Clear cache when disabling Data Saver
  }
}
```

---

## Multi-threading Solutions

### TL;DR

- UI stays on the **main isolate**  
- CPU/IO-heavy data hydration runs in a **background isolate** via `BackgroundLoader.loadUserDataConcurrent`  
- **No shared memory** across isolates (message-passing only)  
- **Persistent storage** (`SharedPreferences`) accessed **only from main isolate**  
- **Connectivity events** decide when to sync or skip

---

### Example

```dart
Future<void> _attemptSync() async {
  if (_isSyncing) return; // re-entrancy guard
  if (!await _profileCacheService.hasPendingUpdate()) return;

  _isSyncing = true;
  try {
    var attempts = 0;
    while (attempts < _maxRetries) {
      try {
        await _usuarioRepository.update(userData);
        await _profileCacheService.clearPendingUpdate();
        break;
      } catch (_) {
        attempts++;
        if (attempts < _maxRetries) await Future.delayed(_retryDelay);
      }
    }
  } finally {
    _isSyncing = false;
  }
}
```

---

## Caching Solutions

### Profile Pending-Update Cache (Deferred Sync)

**Used by:** Profile editing flow  
**Backend:** `SharedPreferences` (JSON payload)

**Keys:**
- `profile_pending_update`
- `profile_pending_update_timestamp`
- `profile_sync_failed_count`

**Strategy:**
- When **Data Saver** is **ON**, save updated `UserModel` to local cache instead of uploading.  
- The **UI immediately reflects** the cached edit.  
- `ProfileSyncService` uploads later (on Wi-Fi or when Data Saver is disabled), then clears the cache.