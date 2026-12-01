# Plan de trabajo

## Criterio general

La pregunta no es "¿están listos técnicamente?" sino **"¿qué radio de daño tiene un error?"**.
Trabajo real desde el principio, pero donde un error no llegue al cliente.

Un período largo de capacitación sin trabajo real es el error más común: la gente
perfecciona el sandbox indefinidamente.

## Escalera

1. **Calibración**: trabajo real sobre sistemas propios, en solo lectura. Produce un
   entregable evaluable sin arriesgar nada. Ejemplo: un reto técnico con casos borde.
2. **Entorno de prueba**: sistemas de cliente sin tocar producción. Cada uno en su rama,
   con PR hacia `main` protegido, y el líder mergea. Si el hosting da preview por rama,
   ven su trabajo en una URL real antes que nadie.
3. **Cliente directo**: recién cuando haya historial.

## Reparto

| Persona | Tipo de trabajo | Por qué |
|---|---|---|
| [nombre] | [auditoría, construcción, operación…] | [qué de su perfil lo justifica] |

## Lo que no se delega

- [Ejemplo: la voz de la marca personal del líder y los mensajes directos a clientes.]
