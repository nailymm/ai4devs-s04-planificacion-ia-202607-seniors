# Entregable · Parte 3 — AI as poke-holes

## Story elegida

**US 5.2: Sincronizar tareas con fecha hacia Google Calendar** (la de AC más densos y el mayor riesgo del PRD).

### Texto criticado (tal cual salió en `output.md`)

**1. USER STORY**  
Como usuario autenticado con Google conectado, quiero que mis tareas con fecha límite se reflejen como eventos en Google Calendar y se actualicen o eliminen cuando cambien en FlowSync, para no copiar fechas a mano.

**3. ACCEPTANCE CRITERIA** (tal cual en `output.md`)
- **Escenario 1: Caso feliz — crear evento**
  - **Dado** que tengo Google conectado y creo o tengo una tarea con fecha límite
  - **Cuando** se sincroniza
  - **Entonces** aparece un evento correspondiente en mi Google Calendar
- **Escenario 2: Actualizar fecha**
  - **Dado** que una tarea con fecha ya tiene evento en Calendar
  - **Cuando** cambio la fecha límite en FlowSync
  - **Entonces** el evento en Google Calendar se actualiza
- **Escenario 3: Completar o borrar tarea**
  - **Dado** que una tarea tiene evento asociado
  - **Cuando** completo o borro la tarea en FlowSync
  - **Entonces** el evento en Google Calendar se elimina o se marca según corresponda
- **Escenario 4: Tarea sin fecha límite**
  - **Dado** que creo una tarea sin fecha límite
  - **Cuando** se evalúa la sincronización
  - **Entonces** no se crea un evento en Google Calendar
- **Escenario 5: Sync inversa no comprometida** `(asumido: fuera de alcance comprometido — nota de producto del PRD)`
  - **Dado** que edito un evento solo en Google Calendar
  - **Cuando** no hay spike/alcance acordado para sync inversa
  - **Entonces** no se exige que FlowSync actualice la tarea en el MVP

---

## Prompt de poke-holes usado

```text
Aquí tienes esta user story con sus criterios de aceptación:
[US 5.2 completa del output.md]

Tu tarea: identifica edge cases, supuestos implícitos,
escenarios faltantes, y dependencias o riesgos no
mencionados. No reescribas la story, solo lista lo
que falta o lo que asumiste.
```

---

## Hallazgos (filtrados, no triviales)

1. **Zona horaria y forma del evento no están decididas.** El PRD marca timezone como riesgo, pero la story no define si la fecha límite es all-day, si tiene hora por defecto, ni en qué TZ se materializa el evento. Sin eso, “aparece un evento correspondiente” es ambiguo para QA y para la API de Google.

2. **“Elimina o se marca según corresponda” es un OR de producto sin criterio.** Completar vs. borrar pueden exigir comportamientos distintos (marcar completado vs. borrar el evento), y el AC deja ambos caminos abiertos. Eso es un supuesto implícito peligroso: dos implementaciones “pasan” el criterio y dan UX distinta.

3. **Falta el ciclo de vida del vínculo tarea ↔ eventId.** No se habla de qué pasa si el usuario borra el evento en Google, si el `eventId` local queda huérfano, ni cómo se re-vincula en el siguiente sync. Dependencia técnica no mencionada y fuente típica de sync drift.

4. **Rate limits y reintentos cruzan con US 5.3 pero no se acotan aquí.** Create/update/delete en lote (p. ej. usuario edita 20 tareas) puede disparar límites de Google. La story asume sync “por cambio” sin backpressure, idempotencia ni orden de operaciones.

5. **Añadir fecha a una tarea que antes no la tenía (y quitarla) no está explícito.** El happy path cubre “tarea con fecha” y “sin fecha → sin evento”, pero no el edge de pasar de sin fecha → con fecha (debe crear) ni de con fecha → sin fecha (¿borrar evento?). Es un escenario faltante fácil de romper en implementación.
