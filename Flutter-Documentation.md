# Eventual Conectivity Solutions

## Solution #1

### Offline-first Profile Updates and Post-offline Sync (Design and Behavior)

Explanation of how the app behaves when offline or on Data Saver Mode, and how it synchronizes user profile changes once connectivity or user settings allow it.

---

#### TL;DR

- If you’re **offline** or **Data Saver Mode** is **ON**, profile updates are saved locally (persistent cache) and the UI shows a “saved locally” message.  
- The **Profile screen** loads cached data first so the user always sees their latest changes.  
- When connectivity returns:
  - **On Wi-Fi:** pending changes sync automatically *(even if Data Saver is ON)*.  
  - **On Mobile data:** pending changes sync automatically **only if Data Saver is OFF**.  
- When **Data Saver is turned OFF**, a manual sync is triggered if there’s a connection.  
- Sync uses **retries with delay**; on success the cache is cleared and a success message is shown.

---

####  Architecture Overview

##### **ConnectivityService** (`connectivity_plus`)
- Emits `ConnectionType.wifi | .mobile | .none`  
- Provides current status and a stream of changes

##### **SettingsService / SettingsProvider**
- Persists Data Saver Mode and other settings (`SharedPreferences`)
- `SettingsProvider` notifies `ProfileSyncService` when Data Saver toggles

##### **ProfileCacheService**
- Persists a single pending profile update across app restarts (`SharedPreferences`)
- JSON-safe serialization (handles Firebase `Timestamp` ↔ `DateTime`)

##### **UsuarioRepository**
- `updateWithDataSaverSupport` decides whether to upload now or cache:
  - Cache when **offline** OR **Data Saver is ON**
  - Upload immediately when allowed

##### **ProfileSyncService**
- Subscribes to connectivity changes
- Triggers sync on:
  - Wi-Fi available *(always)*
  - Mobile data available **AND** Data Saver **OFF**
  - Data Saver toggled **OFF** *(if connected)*
- Retries failed uploads with delay; clears cache on success  
- Emits sync events for logging/telemetry

##### **Profile UI (ProfilePage)**
- Loads cached user data first (if any), else fetches from Firestore  
- Shows Snackbars for “saved locally” vs “synced successfully”

---

### Initialization (App Startup)

**Order matters** to ensure proper detection and auto-sync:

```
SettingsService.init()
ConnectivityService.init()
ProfileCacheService.init()
ProfileSyncService.init(onSyncEvent: …) ← subscribes to connectivity stream
SettingsProvider.init() ← loads persisted settings and wires Data Saver toggles

```

On startup, if Wi‑Fi is available and there’s a pending update, ProfileSyncService attempts a sync.


---

#### Conflict handling
**Strategy:** last-write-wins.
- The most recent local update overwrites remote profile fields on sync.
- If you need field-level merges or versioning, extend the payload with a “lastUpdated” timestamp and implement conditional writes.

---

#### User messages and UX
- When cached (offline or Data Saver ON): orange Snackbar “Your changes have been saved locally and will be uploaded once Wi‑Fi is available or Data Saver Mode is disabled.”


- When uploaded immediately: green Snackbar “Profile updated successfully.”


- After auto-sync: green Snackbar (via global sync event handler or screen messaging)
“Your data has been synchronized successfully.”

---

## Solution #2
## Solution #3

# Local Storage Solutions

# Multi-threading Solutions

# Caching Solutions
