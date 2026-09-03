# Icono y Splash

El icono se genero por codigo (Python + [Pillow](https://pillow.readthedocs.io/),
no Figma/Illustrator) para que sea reproducible y facil de ajustar. El
script no vive en el repo (se corrio suelto en un scratchpad) — esta
pagina documenta la tecnica para poder rehacerlo.

## Diseno

Pin de mapa + campana + punto de alerta, en la linea de Google/Apple
Maps pero con la campana como marca de "aviso".

- **Gota del pin**: circulo + triangulo, pero con las lineas del
  triangulo calculadas como **tangentes reales** al circulo (no una
  cuerda arbitraria). Eso evita la costura/quiebre visible que sale si
  el angulo del triangulo se elige a ojo:

  ```python
  theta = math.acos(r / apex_dist)   # angulo tangente real
  tx = r * math.sin(theta)
  ty = r * math.cos(theta)
  # los puntos (cx-tx, cy+ty) y (cx+tx, cy+ty) son tangentes al circulo
  ```

- **Campana**: arco de circulo (la cupula) + dos curvas Bezier
  cuadraticas muestreadas (los lados que se abren hacia la boca) — un
  poligono de pocos puntos a mano deja facetas visibles a 1024px.

- **Sombra**: silueta del pin duplicada, desplazada, pintada con alpha
  bajo y pasada por `ImageFilter.GaussianBlur`.

- **Antialiasing**: todo se dibuja a **4x** el tamano final
  (`SS = 4`) y se reduce con `Image.LANCZOS` al final — Pillow no
  suaviza bordes al dibujar, asi que sin supersampling los bordes salen
  con dientes de sierra.

## Adaptive icon / safe zone

Android recorta el foreground del icono adaptativo a una mascara
(circulo, squircle, etc. segun el launcher) que solo garantiza un
circulo centrado de ~66% del lienzo. El primer intento posicionaba el
badge de alerta fuera de ese circulo y el launcher lo recortaba.

La correccion mide el **radio real del contenido** (pixel por pixel,
no la diagonal del bounding box, que exagera cuanto hay que achicar) y
reescala centrado para que quepa dentro del radio seguro:

```python
def _max_content_radius(img, bbox, samples=256):
    # distancia maxima desde el centro del arte hasta un pixel opaco
    ...

def fit_to_safe_zone(img, target_radius_fraction=0.325):
    scale = (target_radius_fraction * size) / _max_content_radius(img, bbox)
    ...
```

Esto se usa solo para `app_icon_foreground.png` (adaptive icon Android +
splash) — el `app_icon.png` completo (iOS/legacy) puede sangrar hasta
el borde sin problema, igual que el icono de Apple Maps.

## Archivos fuente

`assets/icon/app_icon.png` (fondo degradado + marca completa) y
`assets/icon/app_icon_foreground.png` (solo la marca, fondo
transparente, ya ajustada a la safe zone) son los dos insumos.

## Regenerar

1. `flutter pub add -d flutter_launcher_icons flutter_native_splash`
   (ya estan en `pubspec.yaml`).
2. Reemplazar los dos PNG en `assets/icon/`.
3. `dart run flutter_launcher_icons`
4. `dart run flutter_native_splash:create`

La configuracion de ambos paquetes (colores, rutas) vive directo en
`pubspec.yaml` bajo `flutter_launcher_icons:` y `flutter_native_splash:`.

## Splash animado

El launch screen nativo (storyboard en iOS, `launch_background.xml` en
Android) **no puede animar** — es una captura estatica que el SO cachea.
El momento vistoso real es `lib/screens/splash_screen.dart`: al arrancar,
`main.dart` muestra `SplashScreen` en vez de `HomeScreen` directamente;
esta reproduce un `AnimationController` de ~1.9s (la marca hace un "pop"
con `Curves.easeOutBack`, el nombre entra deslizando y con fade) y
despues cambia a `HomeScreen` con un `AnimatedSwitcher` (crossfade).

Nota iOS: si el splash se ve "viejo" despues de un cambio, puede ser el
launch screen cacheado por el SO — borrar la app del telefono y volver a
instalar fuerza a iOS a recapturar el snapshot.
