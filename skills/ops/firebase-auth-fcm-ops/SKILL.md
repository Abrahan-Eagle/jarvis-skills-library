---
name: firebase-auth-fcm-ops
description: >
  Firebase Phone Auth (OTP por SMS) + FCM (push) de extremo a extremo: diseño del
  flujo, configuración de consola, códigos de error 17010/17028/18002/missing
  initial state, canales Android, topics, ciclo de token, auditoría y diagnóstico.
  Úsala para implementar, depurar o auditar autenticación por teléfono y push.
license: UNLICENSED
metadata:
  author: JARVIS Global
  version: "1.0"
  scope: [global]
  category: ops
  auto_invoke:
    - "Implementar o depurar Firebase Phone Auth / OTP por SMS"
    - "Implementar o depurar push FCM (canales, topics, tokens)"
    - "Auditoría Firebase OTP + FCM"
    - "Error 17010 / 17028 / 18002 / app-not-authorized / missing initial state"
  triggers: Firebase, Phone Auth, OTP, SMS verification, FCM, push notification, device token, topic, channel_id, 17010, 17028, 18002, Play Integrity, reCAPTCHA, APNs
  related-skills:
    - jarvis-core
    - flutter-otp-kyc-audit-ops
    - systematic-debugging
    - security
    - verification-before-completion
allowed-tools: [Read, Edit, Write, Glob, Grep, Bash, WebFetch, WebSearch, Task]
---

## JARVIS / Cursor (mandatory)

- **Precedencia:** `jarvis-core` > overlay de producto (`<producto>-*`) > esta skill > skills de stack.
- **Auditoría de onboarding/KYC completo** (registro, sesión, identidad, PII): usar `flutter-otp-kyc-audit-ops`. Esta skill cubre el **transporte**: OTP y push.
- **Nunca** des por buena la configuración de consola sin evidencia: SHA, API key y test phones solo se confirman con `signingReport`, `google-services.json` o una llamada real.
- **Fixes de código**: un solo writer tras OK humano en repos con regla "preguntar antes de editar".
- Verify antes de cerrar: `verification-before-completion`.

# Firebase Phone Auth + FCM

## Misión

Implementar, diagnosticar y auditar dos flujos que casi siempre se confunden:

1. **Phone Auth (OTP por SMS)** — prueba que el usuario posee un número.
2. **FCM (push)** — entrega de avisos al dispositivo cuando la app no está en primer plano.

Son módulos distintos: un fallo de SMS no rompe el push y un token FCM inválido no afecta al OTP.

## Regla de oro del diagnóstico

```text
logcat (SDK Firebase)  →  laravel.log (backend)  →  base de datos
Nunca al revés: si no hay línea en el backend, el problema no está en el backend.
```

| Capa | Evidencia | Conclusión si falta |
|------|-----------|---------------------|
| SDK / consola | `codeSent` en logcat | configuración de app (SHA, API key, Play Integrity) |
| Red | petición en log del cliente | URL base, CORS, sesión/token expirado |
| Backend | línea de log del endpoint | la petición nunca llegó |
| Base de datos | perfil/estado actualizado | el handler devolvió error antes de persistir |

## Documentos de esta skill

| Archivo | Contenido |
|---------|-----------|
| [references/phone-auth.md](references/phone-auth.md) | Flujo OTP completo, E.164, operadoras, test phones, catálogo de errores, cooldowns, contrato de endpoints, checklist de verificación |
| [references/fcm-push.md](references/fcm-push.md) | Tipos de mensaje, canales Android, topics, ciclo de token, jobs best-effort, límites, iOS/APNs |
| [references/diagnostics.md](references/diagnostics.md) | Logcat, logs del backend, scripts de preflight, cómo separar Firebase vs backend vs dispositivo |
| [references/audit-rubric.md](references/audit-rubric.md) | Rúbrica y formato de hallazgos para auditar el módulo de punta a punta |

## Principios que no se negocian

1. **El cliente no es autoridad.** Que el SDK diga "verificado" no basta: el backend debe validar el `id_token` (firma, `aud`, `iss`, expiración) y comparar el claim `phone_number` con el número enviado.
2. **Verificación y conveniencia son capas distintas.** El estado de verificación del perfil es la fuente de verdad; cualquier tabla auxiliar (teléfonos, dispositivos) es derivada y su fallo no debe tumbar la verificación.
3. **Un fallo de OTP no reserva recursos.** No escribir filas con restricciones únicas antes de que la verificación cierre OK.
4. **Push es best-effort.** Un fallo de FCM jamás revierte la operación de negocio; se registra y se sigue.
5. **El contenido sensible va en `data`, no en `notification`.** La pantalla de bloqueo muestra el `notification`.
6. **Un canal por tipo de aviso.** Un `channel_id` único para todo hace que pedidos y KYC suenen y se agrupen como chat.
7. **Los números de prueba evitan el límite de SMS, no el bloqueo de dispositivo.** `17010` es del dispositivo/IP: hay que esperar.
8. **No reintentar en bucle.** Cada reintento acerca al bloqueo anti-abuso; el cooldown debe ser visible en la UI.

## Flujo de trabajo

### Implementar

1. Definir el contrato del endpoint (auth, throttle, envelope de error, códigos 409/422/429/503).
2. Backend: validar `id_token` con Admin SDK, comparar claim, persistir en una transacción y tolerar datos derivados incompletos.
3. Cliente: enviar SMS, obtener token, hacer el POST, mapear cada error a copy accionable con código de soporte.
4. Push: definir `type` por evento, canal, si es notification+data o data-only, y qué pantalla abre el tap.
5. Tests: OTP con token mockeado (válido, inválido, mismatch, duplicado, caída del proveedor, número de prueba); push con mock del servicio por tipo y canal.

### Diagnosticar

1. Reproducir **una vez** y capturar logcat + log del backend con marca de tiempo.
2. Clasificar con la tabla de la regla de oro.
3. Si es `17010`, parar y esperar; si es `17028/18002`, revisar huellas y API key; si es `missing initial state`, completar el captcha en la misma ventana.
4. Si `codeSent` existe pero no hay log en el backend, el problema es de red/config del cliente.

### Auditar

Seguir [references/audit-rubric.md](references/audit-rubric.md): fan-out BE / FE / docs, formato `ID · severidad · evidencia archivo:línea · impacto · fix`, y veredicto con estado por ítem.

## Anti-patrones observados en producción real

| Anti-patrón | Consecuencia |
|-------------|--------------|
| Insertar el teléfono antes del OTP | un código fallido "reserva" el número por el índice único |
| Abortar la verificación porque falta un catálogo auxiliar | el test phone deja de funcionar y el usuario no puede verificarse |
| `channel_id` fijo para todos los push | avisos de pedidos suenan como chat |
| Cooldown solo en memoria | reiniciar la app "desbloquea" la UI pero Google sigue bloqueando |
| `visibility: public` con el texto del mensaje | contenido privado en pantalla de bloqueo |
| Un solo proyecto Firebase para todos los entornos con topics globales | un push de test llega a producción |
| Guard de registro de token sin reset en logout | re-login inmediato no re-registra el token |
| Declarar iOS "soportado" sin APNs | push silencioso y pérdida de confianza |

## Cierre

- Evidencia fresca de tests antes de declarar listo.
- Registrar los hallazgos no corregidos como backlog explícito, no como deuda invisible.
- Si el producto tiene overlay (`<producto>-firebase-auth-fcm-ops`), sus datos duros (proyecto, SHA, canales, endpoints) mandan sobre los ejemplos genéricos.
