# Diagnóstico — OTP y push

## Orden de investigación

```text
1. logcat del dispositivo (SDK)
2. log del backend en la misma ventana de tiempo
3. estado en base de datos
4. configuración de consola (solo si 1-3 no explican)
```

Nunca empieces por la consola: la mayoría de fallos son red, sesión o dispositivo.

## Logcat (OTP)

| Señal | Lectura |
|-------|---------|
| `codeSent` | el proveedor aceptó la petición y envió el SMS: el problema ya no está en el SDK |
| `verificationFailed: app-not-authorized` | huella/package/API key |
| `unknown status code: 17028` | app no autorizada |
| `18002` / *not Recognized by Play Store* | sideload; captcha esperable |
| `17010` | bloqueo por dispositivo/IP: parar |
| `missing initial state` / `sessionStorage` | Custom Tab perdió estado |
| `verificationCompleted` automático | SMS Retriever funcionó; no hay que teclear código |

Filtrar por el paquete de la app y borrar el buffer antes de reproducir:

```bash
adb logcat -c
adb logcat | grep -iE "phoneauth|firebase|17028|17010|18002|codeSent"
```

## Log del backend

Eventos recomendados en el endpoint de verificación:

| Evento | Nivel | Significado |
|--------|-------|-------------|
| `received` | info | llegó la petición (con ids, sin token) |
| `token_invalid` | info | el proveedor rechazó el token |
| `phone_mismatch` | warning | el claim no coincide con el body |
| `firebase_unavailable` | warning | fallo de red/Admin SDK |
| `operator_unknown` | warning | número verificado, catálogo auxiliar incompleto; se omite la fila |
| `success` | info | perfil actualizado |

Reglas de logging:

- Nunca el `id_token` completo ni el número completo en producción: longitudes, prefijos o hashes.
- El token FCM, solo prefijo.
- En tests, el canal de log suele estar en `null`: no busques señales de dispositivo en el log de la suite.

## Base de datos

Comprobaciones típicas:

| Consulta | Esperado |
|----------|----------|
| estado de verificación del perfil | `verified_at` no nulo tras un flujo correcto |
| fila auxiliar de teléfono | puede no existir si la operadora es desconocida (correcto) |
| tabla de dispositivos | ≤ límite por perfil, `last_seen_at` reciente |
| duplicados de número | ninguno: el índice único debe impedirlo |

## Separar las tres causas

| Observación | Causa | Siguiente paso |
|-------------|-------|----------------|
| Falla antes de `codeSent` | SDK/consola/dispositivo | SHA, API key, captcha, bloqueo 17010 |
| `codeSent` pero no hay log en backend | red/sesión del cliente | URL base, token expirado, proxy |
| Log en backend con error del proveedor | Admin SDK/credenciales | ruta del JSON, proyecto correcto, reloj del servidor |
| Backend OK y la app muestra error | contrato de respuesta | envelope, códigos, mapeo en el cliente |

## Push

| Observación | Causa probable |
|-------------|----------------|
| Nada llega a ningún dispositivo | credenciales del backend ausentes o proyecto incorrecto |
| Llega a unos sí y a otros no | token obsoleto, permiso denegado, ahorro de batería del fabricante |
| Llega tarde | data-only en Doze; usar `notification` con prioridad alta para avisos urgentes |
| Suena/agrupa como otro tipo | `channel_id` incorrecto para ese `type` |
| Duplicado en foreground | el mismo evento llegó por realtime y por push; usar un guard de entrega |
| Tap abre pantalla equivocada | `type` desconocido y fallback por otro campo del payload |

## Scripts de preflight (si el repo los tiene)

| Script | Qué valida |
|--------|------------|
| `verify-firebase-android-phone-auth.sh` | huella del keystore vs `google-services.json` |
| `phone-auth-device-preflight.sh <serial>` | repo + dispositivo conectado + log del backend |
| `firebase-phone-console-setup.php` | test phone y APIs vía service account |
| `tail-phone-verify-log.sh` | filtra los eventos del endpoint de verificación |

## Cuándo escalar

- El bloqueo `17010` persiste más de 24 h con el dispositivo apagado del flujo.
- `codeSent` nunca aparece con SHA y API key verificados y captcha completado.
- El proveedor responde 5xx de forma sostenida.
- Hay indicios de que dos cuentas comparten número o identidad de teléfono.
