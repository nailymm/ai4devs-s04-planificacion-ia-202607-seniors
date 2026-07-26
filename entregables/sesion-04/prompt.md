# Entregable · Parte 1 — Prompt de descomposición

## Contexto de entrega (para revisores humanos y CodeRabbit)

Este archivo contiene el **prompt ejecutable** usado para descomponer el PRD de FlowSync ([`docs/PRD.md`](../../docs/PRD.md)) en un backlog MVP de user stories.

El prompt no nace de cero: integra automatización ya definida en Cursor:

1. **Skill `user-stories-ai-ready`** — estructura AI-Ready por historia: formato de story, check INVEST (Small & Testable), Acceptance Criteria en Gherkin (Dado/Cuando/Entonces), Non-goals, Definition of Done, enlace OpenSpec y Technical Context separado del “qué”.
2. **Rule “PRD a MVP Backlog”** — desglose jerárquico `[ÉPICA] > [User Story]`, foco estricto en MVP, y story map antes del detalle.

**Adaptación respecto a la automatización habitual:** la rule pide detallar solo la Épica 1 y preguntar antes de continuar; aquí se pide el detalle de **todas** las épicas del MVP en una sola pasada para cumplir el criterio del ejercicio (8–12 stories en `output.md`). El formato de story del enunciado es español (`Como / quiero / para`), no el inglés del skill (`As a / I want / so that`).

El bloque siguiente, entre las marcas `PROMPT START` / `PROMPT END`, es lo que se lanzó contra el PRD.

---

## PROMPT START

```text
Eres un Lead Product Owner y Technical Analyst senior con experiencia en aplicaciones SaaS B2C. Tu trabajo es descomponer un PRD en un backlog MVP de user stories AI-ready, listo para refinamiento y para consumo por desarrolladores o agentes de IA.

# Insumo
Lee exhaustivamente el PRD adjunto (FlowSync MVP). Usa solo lo que esté en el documento.

# Contexto del producto (resumen; valida contra el PRD)
- FlowSync es una app web de tareas personales sincronizadas con Google Calendar.
- Usuario objetivo: knowledge worker 25–45 que ya usa Google Calendar y gestiona pendientes en otra herramienta.
- Hipótesis del MVP: ¿adoptarán un gestor de tareas si elimina la doble gestión tarea/calendario?
- MVP incluye: autenticación, CRUD de tareas con estados, filtrado/organización básica, exportación CSV, sync con Google Calendar.
- Fuera de MVP (NO incluir stories): equipos/tareas compartidas, calendarios distintos de Google, push/email, app nativa, etiquetas/proyectos/subtareas, recordatorios propios, “recordar contraseña”, verificación de email por enlace.
- Sync del MVP es primariamente FlowSync → Google Calendar. Sync inversa completa queda condicionada a spike; no la conviertas en story comprometida salvo que el PRD lo exija explícitamente.

# Objetivo
Generar un backlog inicial del MVP agrupado por épicas/módulos, con user stories verificables.

# Restricciones (non-goals del prompt)
- NO inventes features que no estén en el PRD.
- NO estimes tiempos, story points ni capacidad.
- NO propongas arquitectura, endpoints concretos ni código (el stack del PRD solo puede ir en Technical Context si aporta contexto, no como diseño nuevo).
- NO incluyas nice-to-have, V2 ni post-MVP.
- Si infieres algo no literal en el PRD, márcalo con `(asumido)`.

# Formato exacto de cada User Story
Como [rol], quiero [acción], para [beneficio].

# Proceso de salida (integra rule + skill)

## FASE 1 — MVP Story Map (esqueleto)
Lista jerárquica de épicas y títulos de stories (8–12 stories en total para todo el MVP).
Épicas sugeridas según el PRD (ajusta nombres si hace falta, no inventes módulos nuevos):
1. Autenticación y cuenta
2. Gestión de tareas (CRUD)
3. Organización y filtrado
4. Exportación
5. Sincronización con Google Calendar

## FASE 2 — Detalle de TODAS las épicas
Para cada User Story del mapa, genera este bloque estricto:

#### [US X.Y: Título descriptivo]

**1. USER STORY**
Como [rol], quiero [acción], para [beneficio].

**2. INVEST CHECK**
1–2 líneas: por qué cumple INVEST; enfatiza Small y Testable.

**3. ACCEPTANCE CRITERIA**
3–5 escenarios en Gherkin en español (Dado / Cuando / Entonces):
- Escenario 1: Caso feliz (literal o fiel al PRD)
- Escenario 2–N: caminos tristes / casos límite relevantes (márcalos `(asumido)` si no están en el PRD)

**4. NON-GOALS (Out of Scope)**
2–3 viñetas de lo que esta historia NO incluye.

**5. DEFINITION OF DONE (DoD)**
3–4 viñetas técnicas inferidas del tipo de trabajo (FE/BE/integración), sin inventar arquitectura nueva.

**6. OPENSPEC LINK**
`[OpenSpec Change Link: Ready to link upon Sprint Planning]`

**7. TECHNICAL CONTEXT**
Solo notas del PRD aplicables (stack, NFRs, riesgos). Nada inventado; marca `(asumido)` si hace falta.

# Ejemplo del formato esperado (few-shot; no copies esta story al backlog salvo que el PRD la respalde)

#### [US 0.0: Ejemplo — Crear cuenta]

**1. USER STORY**
Como visitante, quiero crear una cuenta con email y contraseña, para acceder a mis tareas personales de forma privada.

**2. INVEST CHECK**
Es Small (un único flujo de registro) y Testable (validación de email/contraseña y redirección post-registro son observables).

**3. ACCEPTANCE CRITERIA**
- **Escenario 1: Caso feliz**
  - Dado que soy un visitante sin cuenta
  - Cuando registro un email válido y una contraseña de al menos 8 caracteres
  - Entonces se crea mi cuenta y llego a la pantalla de bienvenida del onboarding mínimo
- **Escenario 2: Email ya registrado**
  - Dado que el email ya existe
  - Cuando intento registrarme con ese email
  - Entonces el sistema me indica que el email está en uso y me ofrece ir al inicio de sesión
- **Escenario 3: Contraseña corta** `(asumido: mensaje UX concreto)`
  - Dado que soy un visitante
  - Cuando intento registrarme con una contraseña de menos de 8 caracteres
  - Entonces veo un error comprensible y no se crea la cuenta

**4. NON-GOALS (Out of Scope)**
- No incluye verificación de email por enlace
- No incluye “recordar contraseña”
- No incluye OAuth de Google en el registro

**5. DEFINITION OF DONE (DoD)**
- Validaciones de entrada cubiertas con tests
- Errores mostrados de forma comprensible al usuario
- Sesión post-registro coherente con el mecanismo de tokens del PRD
- Documentación OpenSpec enlazada o placeholder listo

**6. OPENSPEC LINK**
`[OpenSpec Change Link: Ready to link upon Sprint Planning]`

**7. TECHNICAL CONTEXT**
- Auth con access tokens (`@adonisjs/auth`); sin verificación de email en MVP (PRD §3.1)

# Instrucción final
1. Primero el Story Map (Fase 1) con exactamente 8–12 stories repartidas en las épicas del MVP.
2. Luego el detalle completo (Fase 2) de esas mismas stories.
3. Sé estricto con el alcance MVP y transparente con `(asumido)`.
```

## PROMPT END
