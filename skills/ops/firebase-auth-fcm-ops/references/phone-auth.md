# Phone Auth (OTP por SMS)

## Flujo extremo a extremo

```mermaid
sequenceDiagram
    participant U as Usuario
    participant C as Cliente
    participant F as IdP (Firebase Auth)
    participant B as Backend
    participant DB as Base de datos
    U->>C: número + operadora
    C->>F: verifyPhoneNumber(E.164)
    F-->>C: codeSent(verificationId) | verificationCompleted(credential)
    C->>F: signInWithCredential(smsCode)
    F-->>C: usuario + idToken
    C->>B: POST /phone/verify { phone, id_token }
    B->>F: verifyIdToken(id_token)
    F-->>B: claims (phone_number, sub, exp)
    B->>B: claim.phone == body.phone?
    B->>DB: transacción (perfil verificado + tablas derivadas)
    B-->>C: 200 | 409 | 422 | 429 | 503
```

## Validación obligatoria en el backend

| Comprobación | Por qué |
|--------------|---------|
| Firma del `id_token` contra las claves del IdP | impide tokens fabricados |
| `exp` vigente | un token viejo no debe reutilizarse |
| `aud` = proyecto/cliente propio | un token de otra app no sirve |
| `iss` del emisor esperado | evita confusión de tenants |
| `phone_number` del claim == `phone` del body | sin esto se verifica un número y se guarda otro |
| `sub` (UID) único entre perfiles | evita que dos cuentas compartan identidad de teléfono |
| Número ya verificado en otro perfil | 409, no 500 |
| Throttle por usuario/IP | frena fuerza bruta y bucles |

## Estados y persistencia

| Dato | Cuándo se escribe | Notas |
|------|-------------------|-------|
| Verificación del perfil (`phone`, `phone_verified_at`, `uid` del IdP) | solo tras validar el token | **fuente de verdad** |
| Fila en tabla auxiliar de teléfonos | en la misma transacción, si se puede | si el catálogo no reconoce la operadora o el número no es del país, **se omite** con log, no se aborta |

Regla: el estado de verificación nunca depende de que exista la fila auxiliar.

## E.164 y operadoras (caso Venezuela)

- Móvil VE: `+58` + operadora (3) + abonado (7) = 12 dígitos tras el `+`.
- Operadoras habituales: 412, 414, 415, 416, 424, 426.
- Normalizar siempre: aceptar `0412…`, `412…`, `+58412…` y convertir a E.164.
- Un catálogo de operadoras incompleto **no** debe romper la verificación: es dato de presentación.
- Los números de prueba del IdP suelen usar prefijos que no existen en el catálogo real (p. ej. 499). Son el caso canónico de "se omite la fila auxiliar".

## Números de prueba (test phones)

Configuración en el proveedor: hasta 10 pares número + código fijo.

| Ventaja | Límite |
|---------|--------|
| No envía SMS real | Solo funciona en el entorno de desarrollo del proveedor |
| No consume cuota | No evita un bloqueo por dispositivo ya activo |
| Permite pruebas consecutivas | El número debe ser ficticio y estar bien formateado |

E2E recomendado sin operador: número ficticio del país + código fijo, y comprobar que el perfil queda verificado.

## Catálogo de errores y copy

| Código / señal | Significado | Acción del usuario | Acción técnica |
|----------------|-------------|--------------------|----------------|
| `app-not-authorized` / `17028` | app no reconocida (huella, package o API key) | ninguna: es configuración | verificar SHA-1/SHA-256, package y restricciones de API key; reinstalar |
| `18002` / *not recognized by Play Store* | atestación débil en sideload | completar captcha | esperable en sideload; validar de verdad con instalación de tienda |
| `missing initial state` / `sessionStorage` | Custom Tab perdió estado | cerrar pestaña, cancelar y enviar una vez | completar el captcha en la misma ventana; no abrir navegador aparte |
| `17010` / `too-many-requests` / *blocked all requests* | bloqueo por dispositivo/IP | esperar ~20 min sin reintentar | cooldown visible y botón deshabilitado |
| `codeSent` sin SMS | entrega del operador | reintentar más tarde | no es backend; usar test phone para aislar |
| 409 número en otra cuenta | conflicto de unicidad | contactar soporte | no borrar datos sin orden |
| 422 token inválido o mismatch | token expirado o número distinto | solicitar nuevo código | revisar reloj del dispositivo y el body |
| 429 | throttle del backend | esperar | revisar límite del endpoint |
| 503 proveedor caído | fallo del IdP/red | reintentar en minutos | capturar excepción y devolver envelope |

Copy de usuario: mensaje claro + código de soporte corto (`V-1xx`). La jerga técnica (SHA, Integrity, consola) solo en debug.

## Cooldown

- Debe existir un bloqueo local tras el error de rate limit, con cuenta atrás visible.
- El bloqueo local **no** sustituye al del proveedor: reiniciar la app lo borra a él, no al bloqueo real.
- Prohibido reintentar en bucle: cada intento alarga el castigo.

## Checklist de verificación

- [ ] `POST /phone/verify` exige autenticación y tiene throttle.
- [ ] El token se valida con firma, `exp`, `aud`, `iss` y `phone_number == body.phone`.
- [ ] Un token inválido no escribe nada.
- [ ] Un número ya verificado en otro perfil devuelve 409 (no 500).
- [ ] La verificación se completa aunque falle la tabla auxiliar (test phone incluido).
- [ ] El cliente mapea cada error a copy accionable con código de soporte.
- [ ] El cooldown es visible y bloquea el botón.
- [ ] Tests: válido, inválido, mismatch, duplicado, caída del proveedor, número de prueba, sin perfil, sin auth.
