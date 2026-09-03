# Rutas TransMilenio y SITP

El flujo original de la app pide una direccion de destino. Pero quien va en
un bus no piensa en direcciones: piensa en **una ruta y un paradero**. Este
modo cubre eso — eliges la ruta, la app la dibuja tal cual la publica la
agencia, y tocas donde te subes y donde te bajas.

## De donde salen los datos

[TransMilenio publica un feed GTFS](https://datosabiertos-transmilenio.hub.arcgis.com/)
diario en un bucket publico:

```
https://storage.googleapis.com/gtfs-estaticos/GTFS_yyyyMMdd.zip
```

Ese zip pesa ~110MB y descomprimido pasa de **620MB** (solo
`stop_times.txt` son 544MB). Imposible descargarlo y parsearlo en un
telefono, asi que se preprocesa fuera de la app.

## El preprocesamiento (`tool/build_transit_data.py`)

Tres observaciones hacen que 620MB quepan en 8.7MB:

1. **Un shape por ruta.** El feed trae 181.389 viajes pero solo 1.052
   `shape_id` distintos — exactamente uno por ruta. Todos los viajes de una
   ruta recorren el mismo trazado; lo unico que cambia es la hora de salida.
   Basta quedarse con **un viaje representativo por ruta**.
2. **Eso colapsa `stop_times`.** Filtrando por esos 1.052 viajes, los 9,3
   millones de filas se vuelven unas pocas decenas de miles.
3. **Los trazados vienen sobre-muestreados.** Simplificando con
   Douglas-Peucker a ~5.5 m (invisible a nivel calle) los puntos pasan de
   933.440 a 125.549.

Salida:

```
assets/transit/routes_index.json   93 KB  - id, codigo, destino, tipo, # paraderos
assets/transit/routes/<id>.json    1044 archivos - trazado + paraderos ordenados
assets/transit/version.json        fecha del feed usado
```

En el APK todo eso suma ~2.4 MB comprimidos.

Para regenerar:

```bash
curl -O https://storage.googleapis.com/gtfs-estaticos/GTFS_<fecha>.zip
unzip GTFS_<fecha>.zip -d gtfs
python3 tool/build_transit_data.py     # espera ./gtfs, escribe ./transit_out
cp -r transit_out/* assets/transit/
```

## Los tres tipos

El campo `agency_id` del feed ya separa lo que el usuario entiende:

| agency_id | Agencia en el feed | Tipo en la app |
|---|---|---|
| 1, 6 | Troncal, Dual | **TransMi** |
| 2 | Alimentadores | **Alimentador** |
| 3, 4, 5 | Zonal urbano / complementario / especial | **Bus** (SITP) |
| 7 | TransMiCable | cable |

## El flujo en la app

1. Boton de bus junto a la barra de busqueda (`HomeScreen`).
2. `RoutePickerSheet` — filtro por tipo + busqueda. Prioriza coincidencia
   exacta del codigo ("B13"), luego prefijo, luego el nombre del destino.
   Arriba aparecen **Mis rutas** (las guardadas).
3. `RouteMapScreen` — dibuja el trazado completo y **todos** los paraderos.
   Primer toque: donde te subes (verde). Siguiente: donde te bajas (rojo).
   El tramo entre ambos se resalta.
4. Boton de marcador en el AppBar para guardar ese tramo.
5. "Avisarme antes de bajar" abre `TripScreen` con el tramo fijo.

## Como se calcula el tiempo

**La ruta no se calcula, el tiempo si.** El trazado es el publicado; lo que
se estima es cuanto falta:

```
segundos = metros_restantes / (velocidad_promedio_del_tipo / 3.6)
```

Velocidades en `TransitKindLabel.averageKmh`: troncal 24, alimentador 17,
zonal 15, cable 14 km/h. Ningun router modela paradas ni tiempo de ascenso
y descenso, por eso no se usa OSRM aqui.

`RoutePath` (`lib/utils/path_geometry.dart`) precalcula las distancias
acumuladas del trazado, asi que "cuanto falta desde donde voy" es un
snap al vertice mas cercano y una resta.

## Paraderos y nombres

Los nombres del feed traen el vano de abordaje: `Flores B - 4 ó 6-T`,
`Portal Norte T5A`. `cleanStopName()` lo recorta para mostrar `Flores` y
`Portal Norte`, sin tocar los nombres zonales que no tienen ese sufijo.

## Mantener los datos frescos

`TransitUpdateService` consulta el listado publico del bucket **una vez al
dia**, guarda la fecha del feed mas reciente y la compara con la del pack
empaquetado. Si la diferencia pasa de 45 dias, Ajustes lo avisa.

No hay descarga automatica del pack nuevo: eso requeriria hospedar el pack
generado en algun lado publico. Mientras tanto, actualizarlo es correr el
script y publicar una version nueva de la app.
