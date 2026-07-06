# Auditoría de Documentación — FlowSync

**Proyecto:** `full-stack-adonisjs-s5-base-202606-SE-I` · **Fecha:** 2026-07-06 · **Stack:** AdonisJS 7 + React 19 + SQLite + OpenSpec

---

## Auditoría por tipo

| Tipo | Estado | Observación | Ubicación |
|---|---|---|---|
| README del proyecto | **Parcial** | Cubre stack y endpoints del backend, pero falta el flujo completo de onboarding (frontend, `.env`, orden de migraciones). | `README.md`, `backend/README.md` |
| Arquitectura general | **Inexistente** | No hay diagrama ni documento que explique componentes y relaciones. El `CLAUDE.md` lista el stack pero no muestra fronteras ni flujos. | — |
| Documentación de la API | **Parcial** | La tabla del README lista rutas y auth requerida, pero no documenta payloads, códigos de error ni ejemplos. No hay OpenAPI/Swagger; las specs son Markdown narrativo. | `README.md`, `openspec/specs/*/spec.md` |
| Docstrings / JSDoc | **Parcial** | Backend consistente: controllers, transformer y validators tienen JSDoc en español. Frontend sin ningún comentario de documentación. | `backend/app/controllers/*.ts`, `backend/app/transformers/`, `backend/app/validators/` |
| Decisiones técnicas (ADRs) | **Inexistente** | No hay ADRs. No se sabe por qué SQLite, por qué OpenSpec sobre OpenAPI, ni por qué opaque tokens sobre JWT. El propio `docs/README.md` lo reconoce como pendiente. | — |
| Guía operacional | **Inexistente** | Sin instrucciones de despliegue, runbooks ni troubleshooting. No hay docker-compose. | — |
| Convenciones de código | **Completa** | `CLAUDE.md` cubre naming, estructura, patrones y comandos. Es el documento más sólido del proyecto. | `CLAUDE.md` |
| OpenSpec ↔ trazabilidad | **Parcial — divergencia activa** | `GET /api/v1/users/active` tiene tres escenarios en la spec pero **no existe en el código** (no está en routes ni en el controller). Los datos necesarios (`last_seen_at`) sí están implementados. | `openspec/specs/users/spec.md` vs `backend/start/routes.ts` |
| Tests | **Inexistente** | Japa está configurado, pero no hay ningún test escrito. Cero cobertura. | `backend/tests/bootstrap.ts` |
| PRD / Especificación de producto | **Completa** | Documento de requisitos bien estructurado: visión, user stories y criterios de aceptación del MVP. | `docs/PRD.md` |

---

## Top 3 carencias que más duelen

1. **Divergencia spec ↔ código sin detección** — `GET /api/v1/users/active` está especificado pero no implementado, y no hay proceso que detecte este tipo de deriva.
2. **Onboarding incompleto** — Un desarrollador nuevo no puede levantar el proyecto de cero sin preguntar: falta el orden correcto entre backend, frontend, `.env` y migraciones.
3. **Sin ADRs** — El "por qué" de las decisiones clave vive en cabezas, no en el repositorio.

## Top 3 fortalezas que no hay que romper

1. **`CLAUDE.md` como memoria viva** — El artefacto de convenciones más completo y útil del proyecto.
2. **JSDoc consistente en el backend** — Estándar uniforme en todos los controllers y capas de transformación.
3. **PRD como fuente de verdad de producto** — Da contexto de negocio real para tomar decisiones técnicas.

---

## Exploración de formatos (Paso 7)

| Formato | Qué aporta frente a notas sueltas en Markdown |
|---|---|
| **Diagrama C4** | Jerarquía visual (contexto → contenedor → componente → código) que ubica cada pieza sin obligar a construirlo mentalmente desde un párrafo. |
| **ADR** | Preserva el razonamiento: contexto, opciones descartadas y consecuencias asumidas — las notas sueltas solo dicen *qué*, nunca *por qué* ni *qué se rechazó*. |
| **OpenAPI** | Contrato machine-readable que habilita generación de clientes, mocks y validación automática; las notas en Markdown son documentación para humanos, esto es infraestructura ejecutable. |
