# Guia de Desarrollo

## Requisitos

- Flutter con Dart SDK `^3.12.2` (ver `pubspec.yaml`).
- Sin API keys — todo corre contra servicios publicos de OpenStreetMap.

## Setup

```bash
flutter pub get
flutter devices        # ver dispositivos/emuladores disponibles
flutter run             # debug, hot reload
```

## Instalar en un iPhone fisico

`flutter run` en modo **debug** necesita el debugger conectado — si lo
sueltas (o pierdes wifi/cable), iOS mata la app. Para dejarla usable de
verdad sin Xcode/cable conectado, instala en **release**:

```bash
flutter run --release -d <device-id>
```

`flutter devices` da el `<device-id>`. Requiere firma automatica ya
configurada en Xcode (`Automatically signing iOS for device deployment`
deberia salir solo en el log del build).

## Compilar para distribuir

```bash
flutter build apk     # Android — genera build/app/outputs/flutter-apk/
flutter build ios     # iOS — abrir ios/Runner.xcworkspace en Xcode para firmar/subir
```

## Verificar antes de subir cambios

```bash
flutter analyze
flutter test
```

No hay CI configurado todavia — correr esto local es la unica red de
seguridad antes de un PR.

## Estructura rapida

Ver [Arquitectura](Arquitectura) para el detalle; resumen:

```
lib/
  main.dart          # entrypoint, tema, init notificaciones
  models/            # Place, AlertSettings, RouteInfo
  screens/           # UI + estado (splash, home, confirm, trip, settings)
  services/          # I/O: ubicacion, notificaciones, red, storage
  widgets/           # widgets compartidos (tile layer del mapa)
assets/
  icon/              # fuente del icono, ver [Icono y Splash](Icono-y-Splash)
  sounds/alarm.wav
```

## Estilo del codigo

- Sin comentarios que expliquen el "que" — los nombres ya lo dicen.
  Comentarios solo para el "por que" cuando no es obvio (una constante
  ajustada a mano, un workaround de una API externa).
- Sin gestion de estado externa: `StatefulWidget` + servicios estaticos.
- Los servicios son clases con solo metodos estaticos (sin instancias,
  sin inyeccion de dependencias) — coherente en toda la app, mantenerlo
  asi salvo que aparezca una razon concreta para cambiarlo.
