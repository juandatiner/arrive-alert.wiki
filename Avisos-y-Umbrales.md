# Avisos y Umbrales

Tres niveles, cada uno en minutos restantes estimados hasta destino:

1. **Primer aviso** — notificacion silenciosa + vibracion.
2. **Segundo aviso** (opcional) — igual, mas cercano a la llegada.
3. **Alarma final** — siempre activa, no se puede apagar. Sonido en loop
   + vibracion en loop + notificacion a pantalla completa persistente.

## La invariante

`alarma < segundo < primero` — cada aviso debe ser mas grande que el
siguiente, si no la secuencia no tiene sentido. `AlertSettings.normalized()`
la aplica cada vez que cambia cualquier valor.

## El caso que se rompia

Hasta hace poco, la invariante se aplicaba **aunque el segundo aviso
estuviera apagado** — el valor guardado (pero inactivo) de todas formas
le ponia un piso al primer aviso, impidiendo bajarlo. Ahora
`normalized()` solo encadena `primero > segundo` cuando `secondEnabled`
es `true`; si esta apagado, el primer aviso solo respeta `> alarma`.

```dart
if (secondEnabled) {
  second = secondMinutes.clamp(alarm + 1, 90);
  first = firstMinutes.clamp(second + 1, 120);
} else {
  first = firstMinutes.clamp(alarm + 1, 120);
  second = secondMinutes.clamp(alarm + 1, 90); // guardado, pero inerte
}
```

## Encender el segundo aviso

`SettingsScreen._toggleSecondAlert()` no solo prende el switch — necesita
un valor valido para colocarlo:

- Calcula el punto medio entre `alarma` y `primero`.
- Si no hay espacio entero entre ambos (`primero - alarma < 2`), no
  activa nada y muestra un `SnackBar` pidiendo subir el primer aviso o
  bajar la alarma final — nunca falla en silencio.
