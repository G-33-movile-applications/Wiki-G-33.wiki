# Features List

## Juan Diego:
### Sprint 2:
### Sprint 3:
## Pablo:
### Sprint 2:
### Sprint 3:
## Santiago:
### Sprint 2:

1) Analytics View
2) PDF upload
3) Dark Mode

### Sprint 3:

1. Settings View (Left Drawer from Home Screen)

      Added a dedicated configuration screen accessible from the left side of the Home Screen.
      This view contains the Data Saver Mode toggle and placeholders for future settings such as notifications and account info.

- Strategies covered: Local Storage

2. Settings View (Left Drawer from Home Screen)

      Added a dedicated configuration screen accessible from the left side of the Home Screen.
      This view contains the Data Saver Mode toggle and placeholders for future settings such as notifications and account info.

- Strategies covered: Local Storage, Concurrency, Caching, Eventual Connectivity.

3. Eventual Connectivity & Map Cache Feedback
      
      Improved the Home Screen to display clear messages about network status and cache availability:

      1) When the app starts with no internet connection → banner appears: “No internet connection. Some features may be unavailable.”
      2) In the map view, if no cached map data exists and there’s no internet → message appears: “Connect to the internet to download the map for offline use.”

- Strategies covered: Eventual Connectivity, Caching

---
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

## Solution #1

**Settings, cached domain data, and in-memory session state.**  
It is intended for quick reference and can be pasted into the repository docs.

---

### Overview

- **Settings (persistent, lightweight):** `SharedPreferences` (key–value).  
- **Domain data cache (persistent, TTL-based):** `CacheService` (per-user keys, offline-first).  
- **Session state (in-memory, reactive):** `UserSession` (`ValueListenables` for current user/data).  
- **Network-aware background loading:** Connectivity-aware, isolate-based fetch with cache hydration.

---

### Layers

#### 1. Settings persistence (`SharedPreferences`)

- **Service:** `SettingsService` *(singleton)*  
- **Initialization:** Must call `init()` once at startup.  
- **Data stored:**
  - `data_saver_mode_enabled` (bool)
  - `notifications_enabled` (bool)
  - `push_notifications_enabled` (bool)
  - `email_notifications_enabled` (bool)
  - `has_prompted_data_saver` (bool)
  - `last_mobile_data_prompt_time` (ISO-8601 string)
- **Used by:** `SettingsProvider` for reactive UI and toggles.

##### Example (source)

```
// ...existing code...
static const String _data_saver_modeKey = 'data_saver_mode_enabled';

// ...existing code...
Future<void> init() async {
  _prefs = await SharedPreferences.getInstance();
}

// ...existing code...
bool getDataSaverMode() => _prefs.getBool(_data_saver_modeKey) ?? false;
```

#### 2. Network-aware background loading

- Connectivity: ConnectivityService.checkConnectivity() (hard check before fetch).

- Background work: BackgroundLoader.loadUserDataConcurrent(...) (isolate, concurrent fetch).

- Debounce: Prevent duplicate loads while _isLoadingBackground == true.

- Optional manual refresh debounce: _lastRefreshTime (2s window).

- Offline behavior: Skip network, use cache, notify user on manual refresh attempts (forceRefresh == true).

- Tabs/UI: Uses RefreshIndicator and AppBar refresh button to trigger reload (non-forced by default).

Example (source)
```
if (!await connectivity.checkConnectivity()) {
  // offline → cache only
  return;
}

if (!forceRefresh && _hasLoadedFromCache && cacheService.isValid(cacheKey)) {
  // valid cache → skip fetch
  return;
}

// background fetch in isolate
final result = await BackgroundLoader

```

#### 3. Data Saver Mode
- Toggle location: Settings drawer → “Modo Ahorro de Datos”.
- Persistence: data_saver_mode_enabled in SharedPreferences.
- Auto-detection: DataSaverAutoDetector can prompt to enable when on mobile data.
- Side effects (current behavior in code):
  - When DISABLED (turned off): CacheService.clear() is called.
  - When ENABLED (turned on): cache is NOT cleared (comment suggests otherwise; see “Caveats”).

Example (source):

```
Future<void> toggleDataSaverMode(bool value) async {
  _dataSaverModeEnabled = value;
  // ...
  if (value) {
    // Note: no cache clear here (comment suggests it)
  } else {
    _cacheService.clear(); // Clear cache when disabling Data Saver
  }
}
```
# Multi-threading Solutions

## Solution #1

### TL;DR

- UI stays on the **main isolate**; all UI mutations are gated by `mounted` checks and `setState` guards.  
- CPU/IO-heavy data hydration runs in a **background isolate** via `BackgroundLoader.loadUserDataConcurrent`, returning results back to the main isolate.  
- **No shared memory** across isolates — communication is **message-passing only**.  
- **Persistent storage** (`SharedPreferences`) is accessed **only from the main isolate**.  
- **Re-entrancy** is controlled via flags (e.g., `_isLoadingBackground`, `_isSyncing`) and **short debouncing windows** to prevent duplicate work.  
- **Connectivity events** (streams) and **Data Saver state transitions** decide when to sync or skip.

---

### Where Concurrency Is Used

#### Profile Sync (connectivity- and state-driven)

**Goal:**  
Defer profile writes while Data Saver is ON or mobile data is disallowed; auto-sync later.

**Components:**
- **`ProfileCacheService` (main isolate):**  
  Stores pending profile updates in `SharedPreferences` (JSON), with timestamps and retry counters.
- **`ProfileSyncService` (main isolate):**  
  - Listens to `ConnectivityService.connectionStream`.  
  - Tracks Data Saver state transitions.  
  - Triggers `_attemptSync()` when:
    - Wi-Fi is available → always sync pending updates.  
    - Mobile data is available **and** Data Saver is **OFF**.  
    - Data Saver was just disabled **and** there’s any connection.
  - **Re-entrancy guard:** `_isSyncing` prevents concurrent syncs.  
  - **Retry loop:** up to 3 attempts with a 5s delay between tries.

---

### Example (source)

```
// ...existing code...
Future<void> _attemptSync() async {
  if (_isSyncing) return; // re-entrancy guard
  if (!await _profileCacheService.hasPendingUpdate()) return;

  _isSyncing = true;
  try {
    // retry loop with delays
    var attempts = 0;
    while (attempts < _maxRetries) {
      try {
        await _usuarioRepository.update(userData);
        await _profileCacheService.clearPendingUpdate();
        // fire success event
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
// ...existing code...
```

Important constraints:

- SharedPreferences operations (ProfileCacheService) are on the main isolate.
- Connectivity stream callbacks run on the main isolate; they must not block.

# Caching Solutions

## Layers

### Profile Pending-Update Cache (Deferred Sync)

**Used by:** Profile editing flow  
**Backend:** `SharedPreferences` (JSON payload)

**Keys:**
- `profile_pending_update`
- `profile_pending_update_timestamp`
- `profile_sync_failed_count`

**Strategy:**
- When **Data Saver** is **ON** (or policy disallows mobile-data uploads), save updated `UserModel` to local cache **instead of uploading**.
- The **UI immediately reflects** the cached (most recent) edit.
- `ProfileSyncService` uploads later (on Wi-Fi or when Data Saver is disabled), then **clears the pending cache**.


Profile Caching: Code Example


The snippet below shows how to:

1. Initialize `ProfileCacheService`.  
2. Load the pending profile update first (cache-first).  
3. On save, decide between **deferring (cache)** or **uploading (repo)** based on **Data Saver + connectivity**.

```
// ...existing code...
import '../../services/settings_service.dart';
import '../../services/connectivity_service.dart';
import '../../services/profile_sync_service.dart';
// ...existing code...

class _ProfilePageState extends State<ProfilePage> {
  // ...existing code...
  final ConnectivityService _connectivityService = ConnectivityService();
  final SettingsService _settingsService = SettingsService();
  final ProfileSyncService _profileSyncService = ProfileSyncService();
  // ...existing code...

  @override
  void initState() {
    super.initState();
    // Initialize services needed for caching/sync decisions
    () async {
      await _profileCacheService.init();
      await _settingsService.init();
      await _connectivityService.init();
      // Optional: initialize sync service to listen to connectivity/data saver
      await _profileSyncService.init(onSyncEvent: (e) async {
        // You can surface toast/snackbar for sync events here if desired
      });
      await _loadUser();
    }();
  }

  Future<void> _loadUser() async {
    setState(() => _loading = true);
    try {
      //  Prefer pending cached update (user’s latest edits)
      final pending = await _profileCacheService.getPendingUpdate();
      if (pending != null) {
        _user = pending;
        _originalUser = pending;
        _nameController.text = pending.nombre ?? '';
        _emailController.text = pending.correo ?? '';
        _phoneController.text = pending.telefono ?? '';
        _addressController.text = pending.direccion ?? '';
        _selectedDepartamento = pending.departamento;
        _selectedCiudad = pending.ciudad;
        _zipCodeController.text = pending.codigoPostal ?? '';
        _aceptaNotificaciones = pending.aceptaNotificaciones ?? false;
        _modoEntregaPreferido = pending.modoEntregaPreferido ?? 'domicilio';
        setState(() => _loading = false);
        return;
      }

      //  Otherwise fetch from repository (fresh server data)
      final fresh = await _usuarioRepository.getByUid(widget.uid);
      _user = fresh;
      _originalUser = fresh;
      _nameController.text = fresh?.nombre ?? '';
      _emailController.text = fresh?.correo ?? '';
      _phoneController.text = fresh?.telefono ?? '';
      _addressController.text = fresh?.direccion ?? '';
      _selectedDepartamento = fresh?.departamento;
      _selectedCiudad = fresh?.ciudad;
      _zipCodeController.text = fresh?.codigoPostal ?? '';
      _aceptaNotificaciones = fresh?.aceptaNotificaciones ?? false;
      _modoEntregaPreferido = fresh?.modoEntregaPreferido ?? 'domicilio';
    } catch (e) {
      debugPrint('Error loading user: $e');
      if (mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          const SnackBar(content: Text('No se pudo cargar el perfil')),
        );
      }
    } finally {
      if (mounted) setState(() => _loading = false);
    }
  }

  Future<void> _updateUser() async {
    if (!_formKey.currentState!.validate() || _user == null) return;

    // Build updated model from form fields
    final updated = _user!.copyWith(
      nombre: _nameController.text.trim(),
      correo: _emailController.text.trim(),
      telefono: _phoneController.text.trim(),
      direccion: _addressController.text.trim(),
      departamento: _selectedDepartamento,
      ciudad: _selectedCiudad,
      codigoPostal: _zipCodeController.text.trim(),
      aceptaNotificaciones: _aceptaNotificaciones,
      modoEntregaPreferido: _modoEntregaPreferido,
      updatedAt: DateTime.now(),
    );

    setState(() => _updating = true);
    try {
      final dataSaverOn = _settingsService.getDataSaverMode();
      final isWiFi = _connectivityService.isWiFi;

      // Policy: if Data Saver is ON and we're not on Wi-Fi → defer and cache locally
      final shouldDefer = dataSaverOn && !isWiFi;

      if (shouldDefer) {
        await _profileCacheService.savePendingUpdate(updated);
        // UI reflects latest edits immediately
        setState(() {
          _user = updated;
          _originalUser = updated;
          _hasChanges = false;
        });
        if (mounted) {
          ScaffoldMessenger.of(context).showSnackBar(
            const SnackBar(content: Text('Cambios guardados localmente (Ahorro de datos activo)')),
          );
        }
        // Sync will be triggered automatically when Wi-Fi is available
        return;
      }

      // Try uploading immediately
      await _usuarioRepository.update(updated);
      await _profileCacheService.clearPendingUpdate();
      await _profileCacheService.resetSyncFailedCount();

      setState(() {
        _user = updated;
        _originalUser = updated;
        _hasChanges = false;
      });
      if (mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          const SnackBar(content: Text('Perfil actualizado')),
        );
      }
    } catch (e) {
      debugPrint('Error updating user: $e');
      // Cache on failure so changes aren’t lost, and increment retry counter
      try {
        await _profileCacheService.savePendingUpdate(_user!.copyWith(
          nombre: _nameController.text.trim(),
          correo: _emailController.text.trim(),
          telefono: _phoneController.text.trim(),
          direccion: _addressController.text.trim(),
          departamento: _selectedDepartamento,
          ciudad: _selectedCiudad,
          codigoPostal: _zipCodeController.text.trim(),
          aceptaNotificaciones: _aceptaNotificaciones,
          modoEntregaPreferido: _modoEntregaPreferido,
          updatedAt: DateTime.now(),
        ));
        await _profileCacheService.incrementSyncFailedCount();
      } catch (_) {}
      if (mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          const SnackBar(content: Text('Sin conexión. Cambios guardados localmente')),
        );
      }
    } finally {
      if (mounted) setState(() => _updating = false);
    }
  }
  // ...existing code...
}
```
---
### Settings Persistence

Stored in: SharedPreferences (booleans/strings)

Keys include:

- data_saver_mode_enabled

- notifications_enabled

- push_notifications_enabled

- email_notifications_enabled

Behavior:
Not TTL-based; true persistent settings, not cache.
