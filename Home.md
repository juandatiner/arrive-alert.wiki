# Arrive Alert — Wiki

App de Flutter que avisa a tiempo de bajarte del bus, colectivo o taxi:
eliges destino en el mapa, arrancas el viaje, y la app vigila tu ubicacion
en segundo plano hasta sonar una alarma antes de que te pases la parada.

Esta wiki cubre las decisiones que no son obvias solo leyendo el codigo —
el README del repo tiene el resumen rapido y como correr el proyecto.

## Paginas

- **[Arquitectura](Arquitectura)** — como estan organizadas pantallas,
  servicios y modelos, y el flujo de un viaje de principio a fin.
- **[Rutas TransMilenio y SITP](Rutas-TransMilenio-y-SITP)** — como se
  metieron 620MB de GTFS oficial en 8.7MB de assets, y como funciona
  elegir ruta y paraderos en vez de una direccion.
- **[Ciclo de Permisos](Ciclo-de-Permisos)** — por que la app nunca queda
  atascada sin salida cuando el usuario niega ubicacion o notificaciones.
- **[Mapa, Geocodificacion y Rutas](Mapa-Geocodificacion-y-Rutas)** —
  que servicios externos usa (todos gratis, sin API key) y por que se
  descartaron las alternativas "mas bonitas".
- **[Avisos y Umbrales](Avisos-y-Umbrales)** — la logica de
  primer/segundo aviso/alarma final y sus restricciones cruzadas.
- **[Icono y Splash](Icono-y-Splash)** — como se genero el icono (sin
  herramientas de diseño, solo Python/Pillow) y como regenerarlo.
- **[Guia de Desarrollo](Guia-de-Desarrollo)** — setup, correr en
  dispositivo real, compilar release, comandos utiles.

## De un vistazo

| | |
|---|---|
| Plataformas | Android, iOS (Flutter) |
| Idioma de la UI | Espanol |
| Mapa | [`flutter_map`](https://pub.dev/packages/flutter_map) + tiles OpenStreetMap |
| Ruteo | [OSRM publico](http://project-osrm.org/) |
| Geocodificacion | [Nominatim](https://nominatim.org/) |
| Persistencia | `shared_preferences` (favoritos, recientes, ajustes) |
| API keys requeridas | Ninguna |
