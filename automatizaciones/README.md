# Automatizaciones

Los flujos exportados de n8n van en `n8n/`: un `.json` por flujo, con nombre descriptivo.

## Principios

- **La fuente de verdad es `data/`.** Las automatizaciones la leen; no inventan estado.
- **Primero avisan al líder, no al equipo.** Un recordatorio automático con tono de
  reproche hace más daño que un día de atraso. Lo que llega al equipo pasa antes por el líder.
- **Secretos solo en `.env`** (plantilla en `/.env.example`). Revisá cada JSON exportado
  antes de commitearlo: n8n guarda las credenciales aparte, pero las URLs y los IDs pueden filtrarse.
- **Zona horaria explícita.** Si el equipo está en otro país, todo horario automático se
  define en una zona fija.

## Backlog sugerido, de menor a mayor riesgo

| # | Automatización | Disparador | Qué hace | Canal | Riesgo |
|---|---|---|---|---|---|
| A1 | Resumen previo a la reunión | El día anterior | Lee `entregas.csv` y `pendientes.csv` y arma la agenda | Solo el líder | Bajo |
| A2 | Alerta de entregas vencidas | Diario | Detecta entregas vencidas hace 14 días o más | Solo el líder | Bajo |
| A3 | Acta de la reunión | Transcripción nueva | Borrador de `docs/bitacora/AAAA-MM-DD.md` para revisar | Solo el líder | Bajo |
| A4 | Recordatorio de vencimiento | 48 h antes | Aviso neutro: qué se entrega, formato y para cuándo | Equipo | Medio (tono) |
| A5 | Registro de entregas | Formulario | Agrega la fila con estado `entregada` | Interno | Medio |

Empezá por A1. Si en dos semanas no la usaste, no sigas con las demás.

## Dónde vive cada cosa

| Pieza | Opción | Estado |
|---|---|---|
| Base de datos | Los CSV de `data/`, una Google Sheet espejo o Supabase | [definir] |
| Orquestador | n8n (cloud o autoalojado) | [definir] |
| Avisos | Bot de Telegram propio del equipo | [definir] |
