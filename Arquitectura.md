# Arquitectura

Flutter estandar: `screens/` (UI + estado), `services/` (I/O — red, GPS,
notificaciones, almacenamiento), `models/` (datos inmutables). Nada de
gestion de estado externa (no Riverpod/Bloc) — cada pantalla es un
`StatefulWidget` que llama servicios estaticos directamente.

## Flujo de un viaje

```
SplashScreen (intro animada)
      |
      v
HomeScreen ---- busca/toca destino ----> ConfirmTripScreen (bottom sheet)
   |                                            |
   | ubicacion actual (LocationService)         | confirma
   v                                            v
  mapa (flutter_map + OSM tiles)          TripScreen
                                                 |
                                     RoutingService.getRoute() cada
                                     ~15s o 40m de movimiento (OSRM)
                                                 |
                                     _checkThresholds() compara tiempo
                                     restante contra AlertSettings
                                                 |
                        +----------------+----------------+
                        v                v                v
                 primer aviso     segundo aviso      alarma final
                 (AlertService.fireThresholdAlert)   (fireAlarmNotification
                  notificacion silenciosa +           + AlarmPlayer.start()
                  vibracion)                           + vibracion en loop)
```

## Servicios

| Servicio | Responsabilidad |
|---|---|
| `LocationService` | Ciclo de permisos de ubicacion + streams de posicion (foreground service en Android, `allowBackgroundLocationUpdates` en iOS). Ver [Ciclo de Permisos](Ciclo-de-Permisos). |
| `RoutingService` | Pide ruta a OSRM, aplica heuristica de trafico urbano + margen de seguridad x2. Ver [Mapa, Geocodificacion y Rutas](Mapa-Geocodificacion-y-Rutas). |
| `GeocodingService` | Busqueda de direcciones y reverse-geocoding via Nominatim. |
| `NotificationService` | Dos canales de Android separados: avisos silenciosos vs alarma a pantalla completa. Importancia/sonido se fija al crear el canal, por eso no se puede reusar uno solo con parametros por llamada. |
| `AlertService` | Traduce "cuanto falta" en el disparo correcto (notificacion + vibracion, o alarma + audio en loop). |
| `AlarmPlayer` | Loop de audio con `AudioContext` explicito (Android: uso `alarm` con foco de audio; iOS: categoria `playback`) para sonar incluso en silencio. |
| `PlacesHistoryService` | Recientes/favoritos + apodos, persistidos en `shared_preferences`. |

## Modelos

- **`Place`** — direccion + coords + apodo opcional (`displayLabel` prefiere
  el apodo sobre la direccion cruda).
- **`AlertSettings`** — umbrales en minutos para primer/segundo aviso y
  alarma final, normalizados via `AlertSettings.normalized()` para que las
  invariantes (alarma < segundo < primero, cuando el segundo esta activo)
  nunca se rompan. Ver [Avisos y Umbrales](Avisos-y-Umbrales).
- **`RouteInfo`** — puntos de la polilinea, distancia y duracion ya
  ajustada por `RoutingService`.

## Por que no hay backend

Todo corre client-side contra servicios publicos gratuitos (OSM/Nominatim/
OSRM) y almacenamiento local. No hay cuentas de usuario ni sincronizacion
entre dispositivos — los favoritos/ajustes viven solo en el telefono.
