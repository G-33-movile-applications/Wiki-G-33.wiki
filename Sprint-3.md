
# Flutter
- [Documentation](https://github.com/G-33-movile-applications/Wiki-G-33/wiki/Flutter-Documentation)

# Kotlin
- [Documentation](https://github.com/G-33-movile-applications/Wiki-G-33/wiki/Kotlin-Documentation)

# General Info 

## Eventual Connectivity Strategies
# Estrategia de Caching para la App  
## 1. Objetivo  
- Mejorar la **resiliencia** frente a desconexiones de red: si no hay red, que la app aún pueda funcionar con datos previamente cargados.  
- Mejorar la **experiencia de usuario**: evitar pantallas en blanco, “spinners” infinitos, pérdidas de información.  
- Optimizar el **uso de red** y la latencia: aprovechar datos en caché cuando es válido, refrescar sólo cuando sea necesario.

## 2. Filosofía  
- *“On-network response → cache”*: cada vez que la app realiza una petición de red exitosa, se almacena el resultado en la caché local.  
- *“Fallback a caché”*: si la petición de red falla (por desconexión, timeout, etc.), la app recupera los datos disponibles en la caché.  
- Definir políticas de expiración / validez para evitar mostrar datos demasiado antiguos sin aviso.  
- Mantener una capa de “offline-first” en ciertas funcionalidades críticas (por ejemplo, visualización de datos recientes) y “sincronización diferida” en otras (por ejemplo, envíos realizados offline que se intentarán cuando haya red).

## 3. Alcance / Uso típico  
### 3.1 Casos de uso de lectura  
- Al cargar la pantalla principal (“home”), la app intenta hacer una petición.  
  - Si red OK: cargar los datos, mostrar al usuario, y guardarlos en caché.  
  - Si falla o no hay red: recuperar del caché, mostrar lo que haya, e indicar al usuario que puede haber datos desactualizados.  
- Al ver perfil del usuario, historial, notificaciones, etc: usar el mismo flujo.  
### 3.2 Casos de uso de escritura o acciones críticas  
- Si el usuario realiza una acción que requiere red (ej: enviar review, reservar cita, etc) pero no hay conexión:  
  - Guardar localmente la acción pendiente (en “cola de envío”).  
  - Cuando se detecte reconexión, procesar la cola y sincronizar con el backend.  
- Al registrarse o logearse, si no hay red, mostrar avisos claros, y/o impedir avanzar hasta reconexión, dependiendo del caso.

## 4. Arquitectura / Componentes técnicos  
### 4.1 Almacenamiento local  
- Caché de lectura: base de datos ligera o almacenamiento key-value, por ejemplo: SQLite, Room (Android), Hive (Flutter).  
- Cola de acciones pendientes: almacenamiento local persistente para acciones que se enviarán luego.  
- Metadatos: almacenar timestamp de último fetch, estado de sincronización, etc.  
### 4.2 Lógica de petición de red  
Pseudocódigo:

```Dart
func fetchData(endpoint) -> Data {
  if (networkAvailable()) {
    try {
      data = performNetworkRequest(endpoint)
      cache.save(endpoint, data, timestamp=now)
      return data
    } catch (error) {
      // red disponible pero fallo u otro error
      if (cache.has(endpoint)) {
        return cache.get(endpoint)
      } else {
        throw error  // o manejar “no datos”
      }
    }
  } else {
    // sin red
    if (cache.has(endpoint)) {
      return cache.get(endpoint)
    } else {
      throw NoNetworkError()
    }
  }
}
```
4.3 Política de expiración / validez

Al almacenar en caché, registrar timestampLastFetch.

Al recuperar de caché con red disponible, evaluar si el dato es “demasiado antiguo” (por ejemplo, mayor a X minutos/hours) y en ese caso forzar una petición de red o mostrar aviso de “datos desactualizados”.

Opcional: usar un “cache invalidation” para ciertos endpoints críticos (por ejemplo, listas que cambian frecuentemente).

4.4 Detección de red / reconexión

Monitorear cambios en conectividad (WiFi, 4G/5G, offline).

Cuando se detecta reconexión tras offline, intentar tareas pendientes:

Enviar cola de acciones escritas offline.

Refrescar datos en caché si corresponde.

4.5 Visualización de estado de la caché / red

Mostrar al usuario que está “offline” o “mostrando datos en caché” cuando aplica.

Usar UI de “pull to refresh” para que el usuario pueda forzar actualización cuando red vuelve.

Evitar spinners indefinidos o pantallas de bloqueo sin explicación.

4.6 Ejemplos de implementación (tomados de los sprints)

En uno de los proyectos, para la pantalla de “Home Page”: si no hay conexión, se muestra directamente los datos de caché y se habilita “pull to refresh” para intentar de nuevo.

Para otra funcionalidad (“notifications”): los datos se cachean la primera vez que se obtienen con red, luego se muestran offline y cuando vuelve la red se sincroniza nuevas notificaciones.

Uso de una cola de almacenamiento para envíos pendientes (por ejemplo, enviar review cuando se recupere conexión).

5. Recomendaciones para tu proyecto

Define qué endpoints deben seguir esta estrategia: listas de datos, catálogos, perfil usuario, etc.

Define qué datos no deben cachearse o deben tener acceso únicamente online (por ejemplo, datos de login/registro que requieren verificación en backend).

Define capacidad máxima de caché (por ejemplo, número de elementos, tamaño en MB) y políticas de expulsión (por ejemplo LRU).

Implementa pruebas con simulación de estado offline/online para verificar que la app se comporta correctamente.

Ofrece feedback visual al usuario cuando está en modo offline o usando datos en caché, para evitar confusión.

Monitorea métricas: tasa de fallos por conexión, porcentaje de usuarios que usan la app en modo offline, tiempo hasta última sincronización.

Documenta la estrategia en el equipo para que otros desarrolladores sepan cuándo usar caché, cuándo invalidarla, etc.

6. Ejemplo de estructura de carpetas / módulos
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

7. Flujo de datos completo

Usuario abre pantalla → check de conectividad.

Si red disponible → petición al servidor.

Respuesta recibida → mostrar datos + guardar en caché con timestamp.

Si la petición falla → revisar caché:

Si hay datos válidos → mostrar caché + aviso.

Si no hay datos → mostrar mensaje de error / indicar que no hay datos.

Si red no disponible → cargar directamente desde caché:

Si hay datos → mostrarlo + indicar “estás offline / viendo datos guardados”.

Si no hay datos → mostrar pantalla de “sin datos por falta de conexión”.

Cuando usuario realiza una acción de escritura (por ejemplo “enviar review”):

Si red disponible → enviar al servidor normalmente.

Si red no disponible → guardar la acción en la cola local con estado “pendiente”.

Cuando reconexión detectada → tratar cola pendiente: intentar enviar. Si éxito → borrar de cola; si falla → mantener o marcar error. También entonces, si corresponde, refrescar datos principales desde la red y actualizar caché.

8. Consideraciones de validación / seguridad

Asegúrate de que los datos almacenados en caché no incluyan información sensible sin cifrar (por ejemplo tokens, credenciales).

Define tiempo máximo que se considera seguro usar datos en caché antes de requerir una actualización.

Maneja bien los conflictos de sincronización: por ejemplo, si una acción pendiente se realizó offline pero al reconectar el estado en el servidor cambió (slot ya reservado, dato modificado). Debes notificar al usuario del resultado.

Evita pérdidas de memoria o crecimiento ilimitado de la caché o cola offline.

9. Check-list para el equipo

 Identificar endpoints aptos para caching.

 Definir capacidad y políticas de caché (expiración, LRU, etc).

 Implementar módulo de detección de conectividad.

 Implementar flujo “on network response → cache”.

 Implementar flujo “fallback al caché” en caso de fallo de red.

 Implementar cola de acciones pendientes para escrituras offline.

 Añadir UI para mostrar estado offline / datos en caché.

 Añadir métricas / logs para ver comportamiento de caching.

 Probar escenarios offline/online (registro, login, lectura, acción pendiente).

 Documentar la estrategia en la wiki del proyecto.

10. Conclusión

Adoptar una estrategia consistente de caching mejorará significativamente la experiencia de usuario cuando la red sea inestable o nula, y aportará robustez a tu aplicación. Asegúrate de adaptar los detalles a tu stack tecnológico (Android nativo, Flutter, React Native, etc), pero los principios clave — petición de red, almacenamiento, fallback, sincronización — se mantienen.



## Bussines Questions

### Type 2 
How many medicines does a user request through the app?
 