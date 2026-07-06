# Revisión crítica del backlog — FlowSync MVP

> **Fuente adicional**: `masdocs.md` — material de S5 del curso AI4Devs (documentación técnica con IA).
> Contiene ejemplos de código reales del proyecto FlowSync que revelan el stack concreto y el estado de implementación.

---

## 1. ¿Siguen teniendo sentido las historias? ¿El alcance está ceñido al MVP?

Las cinco agrupaciones siguen siendo válidas. Ninguna historia introduce funcionalidades fuera del PRD (sin tareas compartidas, sin Outlook, sin notificaciones push, sin móvil nativo).

**Lo que `masdocs.md` confirma:**

- El criterio de contraseña mínima de 8 caracteres (story de registro, línea 22) es correcto: lo impone VineJS con `vine.string().minLength(8)`. No es una inferencia —está validado en el código.
- La validación de email en VineJS usa `vine.string().email()`, lo que confirma el criterio de formato de email de la story de registro (línea 29, marcado como **(asumido)** → ya no debería estarlo).
- El token de sesión (story de inicio de sesión, línea 65-66) existe como mecanismo real (`oat_*`). El criterio en sí sigue siendo correcto en fondo, aunque su redacción tiene un problema (ver punto 2).

**Un aspecto de scope que cambia:**

La pantalla de bienvenida post-registro (story línea 33) cobra menos peso en un proyecto de máster con plazos ajustados. No está fuera de scope del PRD, pero sí es la story con menor impacto funcional del backlog. Si el equipo necesita priorizar, esta sería la primera candidata a diferir.

---

## 2. ¿Hay historias con criterios de aceptación incompletos o poco verificables?

Sí. Dos casos concretos:

**a) Criterio de ordenación por defecto — no verificable** (`output.md`, líneas 215-216)

> "según el criterio que defina el equipo durante el refinamiento **(asumido — el criterio exacto de ordenación queda a decisión del equipo)**"

Sigue siendo el criterio más problemático del backlog. Bloquea la story para cualquier sprint hasta que se defina el criterio exacto. Con el stack AdonisJS 7 + Lucid ORM, la ordenación se implementará en una query SQL — necesita un `ORDER BY` concreto. Propuesta mínima: ordenar por `due_date ASC NULLS LAST`, tareas sin fecha al final.

**b) Criterio ambiguo en completar/borrar + evento en Google Calendar** (`output.md`, líneas 334-335)

> "el evento correspondiente **se elimina o se marca** en Google Calendar según corresponda"

La disyuntiva sigue sin resolverse. Con el contexto del PRD (dirección primaria FlowSync → Google Calendar), lo razonable es:
- Al **completar** una tarea: eliminar el evento (la tarea ya no es un pendiente).
- Al **borrar** una tarea: eliminar el evento.

Pero esto debe decidirlo el equipo, no asumirse en el criterio.

---

## 3. ¿Hay historias que han cambiado de naturaleza?

Sí, dos cambios relevantes con el nuevo contexto:

**a) Las stories de autenticación han pasado de "por implementar" a "por verificar contra lo construido"**

El material de S5 incluye código real del `AuthController` con el endpoint `POST /auth/login` implementado. Esto significa que las stories del módulo 1 ya no son especificación futura — son criterios de aceptación que deben contrastarse contra la implementación existente. En concreto:

- El endpoint devuelve `{ token: "oat_xxxx", expires_at }` — la story de inicio de sesión debería reflejar que el usuario recibe confirmación de acceso, no solo que "accede al listado".
- La story de cerrar sesión necesita contrastar con cómo AdonisJS 7 invalida tokens (hay un endpoint de logout en el guard `access_tokens`). Si no está implementado, la story sigue siendo especificación; si está, es criterio de verificación.

**b) La story de validación de email ya no es una inferencia**

El criterio del email inválido en la story de registro estaba marcado como **(asumido)** (`output.md`, línea 29). Con el validator VineJS confirmado (`vine.string().email()`), este criterio está implementado de facto. La etiqueta **(asumido)** debe eliminarse de ese criterio.

---

## 4. ¿Hay historias nuevas que deberían estar?

**a) [NUEVA] Página o indicador de error de conectividad con la API** (módulo 5)



---

## Resumen ejecutivo

| # | Hallazgo | Severidad | Acción sugerida |
|---|----------|-----------|-----------------|
| 1 | Criterio de email inválido marcado **(asumido)** pero confirmado por VineJS | Media | Eliminar etiqueta **(asumido)** del criterio |
| 2 | Criterio de sesión activa describe implementación interna, no comportamiento observable | Media | Reescribir en términos de comportamiento de usuario |
| 3 | Criterio de ordenación por defecto no verificable (delega al equipo) | Alta | Bloquear story; definir `ORDER BY` concreto antes del sprint |
| 4 | Criterio ambiguo en completar/borrar + GCal ("elimina o marca") | Alta | Decidir comportamiento exacto; separar en dos criterios |
| 5 | Stories de autenticación deben contrastarse contra `AuthController` ya implementado | Media | Revisión de criterios vs. implementación real |
| 6 | Story de ordenación activa por el usuario ausente | Media | Añadir story en módulo 3 |
| 7 | Story de detalle de tarea individual ausente o implícita en edición | Media | Clarificar o añadir story en módulo 2 |
| 8 | Story de recuperación de contraseña ausente; decisión no documentada | Media | Confirmar con equipo; si se excluye, añadir ADR |
| 9 | Posible story de error de conectividad frontend/backend no considerada | Baja | Evaluar si entra en MVP; si no, documentar como non-goal |

---

## Ajustes que haría al backlog si lo rehiciese hoy

**Ajuste 1: Eliminar la etiqueta (asumido) del criterio de validación de email y reescribir el criterio de sesión activa en términos de comportamiento observable.**
Motivo: El material de S5 muestra el validator VineJS real (`vine.string().email()`, `vine.string().minLength(8)`). Marcar como inferencia algo que el stack impone por defecto introduce ruido innecesario y genera falsa incertidumbre en el equipo. Del mismo modo, el criterio de sesión describía el mecanismo interno (token `oat_*`) en lugar de lo que el usuario experimenta — un error que solo se detecta cuando lees el código real.

**Ajuste 2: Separar la story de "ordenación básica" en dos: una para el orden por defecto del sistema y otra para la ordenación activa iniciada por el usuario.**
Motivo: Al generar el backlog en S4 traté "filtrado y ordenación básica" como un único concepto. El material de S5, al mostrar cómo Lucid ORM construye queries con `ORDER BY` dinámico, hace evidente que son dos comportamientos distintos con criterios distintos. La ordenación por defecto es responsabilidad del backend; la ordenación activa es una acción del usuario en el frontend. Mezclarlas en una sola story habría generado un criterio inacabable o un malentendido en el sprint.

**Ajuste 3: Añadir al inicio del backlog una sección de dependencias entre módulos, no solo la agrupación por módulo funcional.**
Motivo: Revisar el backlog junto al diagrama de secuencia de S5 (`Cliente React → AdonisJS API → SQLite`) hace visible algo que no estaba explicitado: el módulo 5 (sincronización) depende de que el módulo 2 (CRUD de tareas) esté terminado, y el módulo 2 depende del módulo 1 (autenticación). Sin ese mapa de dependencias, un equipo podría arrancar el módulo de exportación CSV antes de tener la autenticación estable, lo que en un stack con tokens `oat_*` y guards de AdonisJS genera bloqueos que no estaban visibles en el backlog plano.

**Ajuste 4: Documentar explícitamente como non-goal la recuperación de contraseña en lugar de simplemente omitirla.**
Motivo: La ausencia silenciosa de una story de recuperación de contraseña es una decisión implícita que cualquier developer nuevo en el proyecto podría interpretar como un olvido. El material de S5, centrado en ADRs como memoria institucional, refuerza el principio de que las decisiones de no hacer algo merecen el mismo registro que las de hacerlo. Un comentario de dos líneas al final del módulo 1 del backlog —"fuera del MVP: recuperación de contraseña; razón: alcance acotado del máster"— habría eliminado esa ambigüedad desde el día uno.

---

## Resumen de ajustes

| # | Ajuste | Motivo clave |
|---|--------|--------------|
| 1 | Eliminar la etiqueta *(asumido)* de la validación de email y reescribir el criterio de sesión en términos de comportamiento observable | VineJS impone esas reglas por defecto; describirlas como inferencia introduce ruido. El criterio de sesión exponía el token `oat_*` interno en lugar de lo que el usuario experimenta. |
| 2 | Separar la story de "ordenación básica" en dos: orden por defecto del sistema vs. ordenación activa iniciada por el usuario | Son comportamientos con propietarios distintos: el backend decide el orden por defecto; el usuario desencadena el dinámico. Mezclarlos genera criterios inacabables o malentendidos en el sprint. |
| 3 | Añadir al inicio del backlog un mapa de dependencias entre módulos | El diagrama `Cliente React → AdonisJS API → SQLite` de S5 hace visible que Auth → CRUD → Sincronización. Sin ese mapa, un equipo puede arrancar exportación CSV antes de tener autenticación estable. |
| 4 | Documentar explícitamente la recuperación de contraseña como *non-goal* en lugar de omitirla | Una ausencia silenciosa parece un olvido. Siguiendo el principio ADR de S5, las decisiones de *no hacer* merecen el mismo registro que las de hacer. |
