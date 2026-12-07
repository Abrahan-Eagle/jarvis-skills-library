# FCM — push

## Tipos de mensaje

| Tipo | Comportamiento | Cuándo usarlo |
|------|----------------|---------------|
| `notification` + `data` | El sistema muestra la notificación; la app no ejecuta código en background. | Avisos que el usuario debe ver: chat, pedidos, estado de cuenta. |
| data-only | Solo ejecuta código de la app. Si el proceso está muerto, no se muestra nada. | Sincronización silenciosa, badges, actualizaciones internas. |
| Topic (fan-out) | El proveedor distribuye a todos los suscritos; no requiere tokens. | Avisos masivos de bajo riesgo (novedades, promociones). |

Reglas:

- El cuerpo de `notification` es visible en la pantalla de bloqueo: **nunca** contenido privado.
- El contenido sensible (extracto de mensaje, datos del pedido) va en `data`.
- Los valores de `data` deben ser strings; los booleanos se envían como `"true"`/`"false"`.
- Payload máximo 4.096 bytes.
- En Android 8+ el `channel_id` decide importancia, sonido y agrupación.

## Canales (Android 8+)

Un canal por tipo de contenido, creado al iniciar la app con ID estable:

| Canal | Importancia | Sonido | Uso |
|-------|-------------|--------|-----|
| Chat | High | recurso propio | mensajes |
| General | High | sistema | pedidos y transacciones |
| Cuenta | High | sistema | verificación, documentos, moderación |
| Novedades | High/Default | sistema | topics de productos |

Reglas:

- El `channel_id` y el sonido deben coincidir **exactamente** entre backend y app; un canal que no existe en la app hace que Android use el canal por defecto sin avisar.
- Todo canal que se use para publicar debe crearse con `createNotificationChannel`. En Android 8+ publicar en un canal inexistente **no muestra nada** (logcat: *No Channel found for pkg*).
- Si un `type` no encaja en el prefijo esperado (p. ej. `dispute_opened` sin `order_`, o `moderation_warning` sin `kyc_`), enumerarlo explícitamente en el enrutado del cliente: caer en la rama de chat muestra acciones de mensajería y rompe el tap.
- Un recurso de sonido inexistente en el APK silencia la notificación.
- Cambiar el sonido de un canal existente no tiene efecto: hay que crear un ID nuevo (`..._v2`) y actualizar ambos lados.
- En foreground la app crea su propia notificación local: debe usar el mismo canal que el backend para que la experiencia sea consistente.

## Ciclo de vida del token

| Etapa | Acción |
|-------|--------|
| Login / arranque con sesión | obtener token, enviarlo al backend |
| Rotación (`onTokenRefresh`) | re-enviar el token nuevo |
| Logout | borrar el token en el backend **antes** de invalidar la sesión, luego `deleteToken()` local |
| Varios dispositivos | tabla de tokens por perfil, con límite y purga de los más antiguos |
| Token inválido (`not registered`, `not found`) | eliminarlo en el backend al primer envío fallido |
| Cambio de dueño del dispositivo | reasignar el token al perfil actual y limpiar el legacy del anterior (no responder 403: filtra titularidad) |

Anti-patrones:

- Guard temporal ("no registrar de nuevo en 60 s") sin resetear en logout: el re-login inmediato se salta el registro.
- Registrar el token antes de tener sesión válida: el backend no sabe de quién es.
- Enviar a un token legacy único cuando existe la tabla multi-dispositivo (solo como fallback).

## Envío en el backend

| Práctica | Razón |
|----------|-------|
| Enviar fuera del hilo de la petición (`afterResponse` / cola) | la latencia del proveedor no debe penalizar el 201 |
| Best-effort con try/catch y log | el push nunca revierte la operación de negocio |
| Un canal por tipo | evita que todo suene igual |
| Purgar tokens muertos | evita reintentos eternos |
| Loguear sin exponer el token completo | solo prefijo + datos no sensibles |
| Topic por entorno o proyecto separado | los topics son globales del proyecto |

## Límites y cuotas

| Límite | Valor típico |
|--------|--------------|
| Payload | 4.096 bytes |
| Topics por app | sin límite práctico, pero la suscripción es por token |
| Entrega en background | el sistema puede agrupar o retrasar data-only |
| Doze / ahorro de batería | los fabricantes agresivos pueden retrasar push; `notification` con prioridad alta es más fiable |

## iOS / APNs

Sin esto no hay push en iOS:

- `GoogleService-Info.plist` en el proyecto iOS.
- Capacidad Push Notifications + `aps-environment` en entitlements.
- `UIBackgroundModes: remote-notification` si se necesitan data messages.
- Bloque `apns` en el mensaje del backend (alert, sound, badge, `content-available`).
- Clave APNs (.p8) subida al proyecto Firebase.

Si falta cualquiera de estos, el estado correcto es **"iOS no soportado"**, no "degradado".

## Checklist de verificación

- [ ] Cada `type` de push tiene canal definido y ese canal existe en la app.
- [ ] El sonido personalizado solo se referencia en el canal que lo tiene empaquetado.
- [ ] Contenido privado fuera de `notification`.
- [ ] Registro del token tras login y en cada rotación.
- [ ] Logout revoca en backend y borra local, sin dejar el guard bloqueando el re-registro.
- [ ] Tokens inválidos se purgan.
- [ ] Envíos fuera del hilo de la petición y con try/catch.
- [ ] Tests por tipo: canal esperado, payload string, fallo del proveedor no bloquea negocio.
- [ ] Topic documentado como global y con mitigación por entorno.
