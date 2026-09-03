# Ciclo de Permisos

Regla de diseno: **negar un permiso nunca deja la app inservible**. Siempre
hay una accion visible (reintentar, o abrir el ajuste correcto) y la app
explica que le falta y por que.

## Ubicacion (`LocationService.ensurePermissions`)

`Geolocator.checkPermission()`/`requestPermission()` por si solos devuelven
un enum plano que no distingue "el GPS esta apagado" de "el usuario dijo
que no". `LocationService` lo traduce a `LocationAccessResult`:

| Resultado | Causa | Que hace la UI |
|---|---|---|
| `serviceDisabled` | GPS/ubicacion apagado a nivel de SO | Boton **Abrir ajustes de ubicacion** (`Geolocator.openLocationSettings()`) |
| `denied` | El usuario nego el prompt (SO puede volver a preguntar) | Boton **Reintentar** (vuelve a pedir el permiso) |
| `deniedForever` | Denegado permanente / restringido — el SO ya no muestra el prompt nativo | Boton **Abrir ajustes de la app** (`Geolocator.openAppSettings()`) |
| `whileInUse` | Concedido solo en primer plano | Viaje funciona, pero `TripScreen` muestra un banner sugiriendo subir a "Siempre" para que los avisos lleguen con pantalla apagada |
| `always` | Concedido en segundo plano | Todo funciona sin avisos |

El ciclo completo (`ensurePermissions(background: true)` en `TripScreen`):

1. Si el servicio de ubicacion esta apagado, corta ahi — pedir permiso no
   sirve de nada sin el servicio activo.
2. Si esta `denied`, pide una vez (`requestPermission()`) — el SO puede
   mostrar el prompt nativo.
3. Si sigue `denied` o paso a `deniedForever`, se devuelve tal cual para
   que la pantalla ofrezca la accion correcta.
4. Si el llamador pidio `background: true` y solo se obtuvo `whileInUse`,
   se pide una segunda vez (en Android algunos OEM lo suben en el mismo
   dialogo; en iOS esto no muestra un segundo prompt — se necesita ir a
   Ajustes, de ahi el banner en `TripScreen`).

`HomeScreen` y `TripScreen` guardan el `LocationAccessResult` en estado y
`_buildError()` arma el mensaje + boton segun el caso — nunca un mensaje
generico sin salida.

## Notificaciones

`main.dart` pide el permiso una vez al arrancar
(`NotificationService.requestPermissions()`), pero si el usuario lo niega
ahi no hay una segunda oportunidad automatica: `SettingsScreen` chequea
`Permission.notification.status` (via `permission_handler`) cada vez que
la app vuelve a primer plano (`WidgetsBindingObserver`) y, si no esta
concedido, muestra una tarjeta con boton **Activar** (pide de nuevo) o
**Ajustes** (si ya esta `permanentlyDenied`).

Sin este permiso la app sigue siendo usable: el sonido/vibracion de la
alarma final no dependen de notificaciones (ver `AlarmPlayer` en
[Arquitectura](Arquitectura)), solo se pierde el aviso visual en pantalla.
