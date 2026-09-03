# Mapa, Geocodificacion y Rutas

Todo corre contra servicios publicos y gratuitos de OpenStreetMap. Cero
API keys, cero costos — a cambio, hay que respetar sus politicas de uso
(no son para trafico masivo en produccion; ver
[OSM Tile Usage Policy](https://operations.osmfoundation.org/policies/tiles)
si esto crece).

## Mapa (`lib/widgets/map_style.dart`)

`MapTileLayer` usa `tile.openstreetmap.org` — el estilo por defecto,
"crudo" comparado con Google Maps, pero es la unica opcion gratis y sin
key que realmente funciona desde una app movil. Se probaron dos
alternativas mas bonitas y ambas se descartaron:

- **CARTO Voyager/Positron** (`basemaps.cartocdn.com`) — visualmente muy
  cercano a Google Maps, pero CARTO movio sus tiles raster detras de una
  API key de pago; sin key devuelve un tile con la marca de agua
  "API KEY REQUIRED".
- **Wikimedia** (`maps.wikimedia.org/osm-intl`) — gratis y sin key en
  teoria, pero su servidor devuelve `403` a clientes que no sean
  navegador (bloquea por `User-Agent`/`Referer`), incluso configurando
  `userAgentPackageName` en `flutter_map`.

Si en el futuro se quiere un estilo mas pulido, la opcion realista es
pagar un tier gratuito con key (Stadia Maps, MapTiler) o migrar a tiles
vectoriales con [OpenFreeMap](https://openfreemap.org/) (gratis, sin key,
pero requiere el paquete `vector_map_tiles` en vez de `TileLayer` raster).

## Geocodificacion (`GeocodingService`)

[Nominatim](https://nominatim.org/) publico:

- `search()` — autocompletar al escribir en `HomeScreen`.
- `reverse()` — resuelve una direccion cuando el usuario toca un punto
  del mapa directamente en vez de buscar.

## Ruteo (`RoutingService`)

[OSRM publico](http://project-osrm.org/) (`router.project-osrm.org`),
perfil `driving`. Dos ajustes encima de la respuesta cruda:

1. **Heuristica de trafico urbano** — OSRM ignora el trafico por
   completo, asi que su duracion cruda asume velocidad de autopista
   vacia. Si la velocidad implicita supera `_urbanDrivingCeilingKmh`
   (28 km/h), se escala la duracion hacia arriba proporcionalmente.
2. **Margen de seguridad x2** (`_safetyFactor`) — despues de la
   heuristica anterior, la duracion se duplica. Es deliberado: es mejor
   avisar de mas (el usuario se prepara con calma) que avisar tarde y
   que se pase la parada. Si algun dia se vuelve demasiado conservador,
   ese es el numero a tocar.
