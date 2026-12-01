# data/

Datos estructurados del equipo. Es lo que leen los scripts y n8n, así que el formato importa.

| Archivo | Qué es |
|---|---|
| `equipo.json` | Una entrada por persona: perfil, roles sugeridos y notas de liderazgo |
| `entregas.csv` | Una fila por tarea y persona: asignada, vence, estado y revisión |
| `pendientes.csv` | Compromisos del líder (`P…`) y compuertas (`G…`) |
| `privado/` | **Fuera del repo** (`.gitignore`): emails, teléfonos, documentos de identidad |

## Estados de una entrega

`asignada` → `entregada` → `en_revision` → `aprobada` / `a_corregir`

Otros: `bloqueada` (depende de un pendiente) y `sin_registro` (falta cargar qué pasó).

## Reglas

- Fechas en ISO: `AAAA-MM-DD`.
- Personas por `id`, nunca por nombre.
- Nada de datos de clientes ni credenciales.
- Alerta sugerida: una entrega vencida hace 14 días sin estado `entregada` es una
  conversación pendiente, no un reproche automático.
