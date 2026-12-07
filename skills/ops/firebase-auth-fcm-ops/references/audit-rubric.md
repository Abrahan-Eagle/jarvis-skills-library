# Rúbrica de auditoría — Firebase OTP + FCM

## Preparación

1. Fijar el alcance: rutas de verificación, servicio de push, controlador de tokens, emisores, jobs, cliente (servicio/proveedor/pantalla), manifiesto Android, proyecto iOS, tests y documentación.
2. Confirmar el estado base: suites en verde antes de tocar nada.
3. Fan-out de tres workers read-only (BE, FE, docs) y síntesis en la sesión principal.

## Dimensiones

| ID | Dimensión | Qué busca |
|----|-----------|-----------|
| D1 | Bugs / lógica | estados incoherentes, race conditions, reintentos, flujos rotos, edge cases |
| D2 | Coherencia | contrato API ↔ cliente, docs ↔ código, nombres de canal/topic, rutas legacy |
| D3 | Seguridad | validación del token, autorización, PII en logs y notificaciones, secretos |
| D4 | Rendimiento / DB | llamadas síncronas al proveedor, N+1, índices, purgas |
| D5 | Calidad / DX | tests faltantes, duplicación, deuda, observabilidad |

## Severidad

| Nivel | Significado |
|-------|-------------|
| P0 | Bloqueante: seguridad crítica, pérdida de datos o flujo principal caído |
| P1 | Crítico: rompe un caso de uso documentado o deja usuarios sin poder verificarse |
| P2 | Alto: comportamiento incorrecto visible (canal equivocado, notificación duplicada) |
| P3 | Medio: degradación o riesgo acotado |
| P4 | Bajo: mejora, consistencia, DX |

## Formato de hallazgo

```markdown
### [P2] FCM-CHANNEL — Todos los push usan el canal de chat
- **Evidencia:** `app/Services/FirebaseService.php:111` → `'channel_id' => 'chat_messages_v3'`
- **Impacto:** pedidos, KYC y documentos suenan y se agrupan como mensajes de chat.
- **Fix propuesto:** parámetro `channelId` por tipo + constante compartida con la app.
```

Sin evidencia `archivo:línea` el hallazgo no entra.

## Checklist por capa

### Backend — verificación

- [ ] Auth + throttle en el endpoint.
- [ ] Firma, `exp`, `aud`, `iss` del token.
- [ ] `phone_number` del claim == body.
- [ ] UID del proveedor único por perfil.
- [ ] Transacción y mapeo de conflicto a 409.
- [ ] Escrituras auxiliares tolerantes a fallo.
- [ ] Logs sin tokens ni números completos.

### Backend — push

- [ ] Canales por tipo y sonido correcto.
- [ ] `notification` sin contenido sensible.
- [ ] Envíos fuera del hilo de la petición.
- [ ] Best-effort con try/catch.
- [ ] Purga de tokens inválidos.
- [ ] Límite y antigüedad de tokens.
- [ ] Topic documentado y mitigación entre entornos.
- [ ] APNs si se declara soporte iOS.

### Cliente

- [ ] Estados del proveedor de OTP sin carreras (sesiones y callbacks tardíos).
- [ ] Cooldown visible y persistente mientras dure el bloqueo real.
- [ ] Mapeo de errores a copy accionable + código de soporte.
- [ ] Permiso de notificaciones solicitado (Android 13+).
- [ ] Registro de token tras login y en rotación.
- [ ] Logout revoca y no bloquea el re-registro.
- [ ] Guard de entrega frente a duplicados realtime + push.
- [ ] Taps en cold start con cola por tipo.
- [ ] Sin texto sensible en notificación local.

### Documentación

- [ ] Cada afirmación verificable contra código.
- [ ] Sin contradicciones entre documentos.
- [ ] Datos duros (proyecto, SHA, canales, endpoints) en una sola fuente.
- [ ] Histórico separado del runbook vigente.

## Veredicto

```markdown
## Veredicto
**<Sin hallazgos | Con hallazgos>** (<n> P0/P1/P2/P3/P4).
<2-4 líneas: qué está bien resuelto y qué es lo accionable.>

## Estado por ítem
- **Corregido en esta auditoría:** …
- **Backlog:** … (con fix propuesto)
```

## Reglas de honestidad

- No inventar hallazgos para llenar la tabla.
- Confirmar o refutar explícitamente los hallazgos heredados de auditorías previas.
- Un hallazgo de seguridad no se descarta por consenso de workers: manda la evidencia.
- Si no se puede verificar algo (p. ej. comportamiento real de APNs sin dispositivo), decirlo y marcarlo como no verificado.
