# [NOMBRE DEL EQUIPO]

Contexto permanente para cualquier sesión de IA que trabaje sobre este equipo.
Última actualización: [AAAA-MM-DD].

> **Si sos un agente de IA y ves `[CORCHETES]` sin completar:** antes de cualquier otra
> tarea, ofrecé completar la plantilla entrevistando al líder, de a una pregunta por vez.

## Qué es esto

[Quién lidera, qué hace el negocio, por qué existe este equipo y qué se espera de él.]

Stack habitual: [herramientas: n8n, Supabase, Google Workspace, CRM…]

## El equipo

| Persona | Rol | Cómo trabaja mejor |
|---|---|---|
| [nombre] | [rol] | [ver docs/perfiles/] |

Detalle de cada persona en `docs/perfiles/`. Datos de contacto, nunca acá.

## Lo que hay que tener en cuenta siempre

[Los 3 a 6 principios que condicionan cómo se asigna trabajo a este equipo en particular.
Ver ejemplos en `docs/02-como-liderar.md`.]

## Reglas del equipo

- [Ritmo de reuniones: día, hora y zona horaria]
- [Qué pasa si alguien no entrega]
- Lo de los clientes no se cuenta afuera.

## Antes de darles trabajo de cliente

Compuertas (estado en `data/pendientes.csv`):

1. Confidencialidad firmada.
2. Accesos propios con rol limitado. Nunca las credenciales del líder.
3. Solo lectura primero. Escritura recién después de una entrega cerrada.
4. Revisión obligatoria: nada se mergea ni se despliega sin que el líder lo mire.

## Estructura del repo

- `docs/` — contexto, cómo liderar, estado vigente y plan
- `docs/perfiles/` — una persona por archivo
- `docs/bitacora/` — una entrada por reunión, no se reescribe
- `data/` — datos estructurados. Fuente de verdad para automatizaciones
- `automatizaciones/` — diseño y flujos exportados

## Cómo mantener la memoria

- Después de cada reunión: nueva entrada en `docs/bitacora/`, y actualizar
  `data/entregas.csv` y `data/pendientes.csv`. `docs/03-estado.md` es solo el presente.
- Datos personales en `data/privado/` (fuera del repo). Secretos solo en `.env`.
- Si `data/` y un documento se contradicen, manda `data/` y se corrige el documento.
