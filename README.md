# Liderar con IA

**Una plantilla para dueños de negocio que lideran un equipo potenciado por inteligencia artificial.**

Le da a tu equipo una memoria ordenada: quién es quién, qué se pidió, qué se entregó, qué
se decidió y qué falta. Está pensada para que vos y tus agentes de IA (Claude Code, ChatGPT,
n8n) trabajen sobre la misma fuente de verdad.

> Nació liderando un equipo real de pasantes en ST Labs. Esta es la versión limpia, sin
> datos de nadie, lista para que la uses con tu equipo.

## El problema que resuelve

Cuando un equipo trabaja con IA, el cuello de botella deja de ser hacer el trabajo y pasa a
ser **el contexto**. Las decisiones quedan en un audio de WhatsApp, las tareas en la cabeza
del líder y cada sesión de IA arranca de cero. Esta plantilla pone ese contexto por escrito,
en un formato que lee una persona y también una máquina.

## Qué trae

```
CLAUDE.md                  Contexto permanente: lo primero que lee cualquier agente de IA
docs/
  01-contexto.md           Para qué existe el equipo y cómo funciona
  02-como-liderar.md       Principios para asignar trabajo y dar feedback
  03-estado.md             Estado vigente: decisiones, pendientes, bloqueos
  04-plan-de-trabajo.md    Escalera de riesgo y compuertas antes de tocar clientes
  perfiles/                Un archivo por persona (cómo trabaja mejor)
  bitacora/                Una entrada por reunión. No se reescribe
data/
  equipo.json              El equipo en formato estructurado
  entregas.csv             Una fila por tarea y persona
  pendientes.csv           Compromisos del líder y compuertas
automatizaciones/
  README.md                Backlog de automatizaciones, de menor a mayor riesgo
  n8n/                     Flujos exportados en JSON
.env.example               Variables necesarias, sin valores
.gitignore                 Secretos y datos personales fuera del repo desde el día uno
```

## Cómo usarla

1. Arriba a la derecha: **Use this template → Create a new repository**.
   **Hacé tu copia privada**: va a tener datos de tu equipo.
2. Cloná tu repo y abrilo con Claude Code (o tu agente de IA).
3. Pedile: *"Leé CLAUDE.md y ayudame a completar la plantilla con mi equipo."*
   Te va a entrevistar y completar los `[CORCHETES]`.
4. Borrá las filas de ejemplo de `data/` (las que empiezan con `ejemplo`).
5. Después de cada reunión: una entrada nueva en `docs/bitacora/` y actualizar `data/`.

## Tres reglas que no se negocian

- **Datos personales fuera del repo.** Emails, teléfonos y documentos de identidad van en
  `data/privado/`, que el `.gitignore` excluye.
- **Secretos solo en `.env`.** Nunca en un JSON exportado ni en un commit.
- **Lo de los clientes no entra acá.** Este repo es del equipo, no del cliente.

## Licencia

MIT. Usala, adaptala y compartila.
