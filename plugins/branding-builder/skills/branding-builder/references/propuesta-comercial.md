# Propuesta comercial: cómo se hace

Plantilla de diapositivas 16:9 para enviar o presentar una propuesta a un cliente concreto. Se ofrece cuando la pregunta de arranque 3 incluye **presentaciones comerciales**, cuando el usuario la pide con `/branding-cambio` («añade una plantilla de propuesta al kit») o cuando pide una propuesta para un cliente y la marca ya tiene kit. Aquí solo está la estructura y el criterio: colores, tipografías, motivo gráfico, logo, fotos y textos salen siempre del kit de la marca que la va a usar.

## Formato

- Artifact de tipo **Slides** (16:9, 1920×1080), con el Design System de la marca enlazado. Si no hay tipo Slides, la misma estructura en HTML a 1920×1080 y PDF con `render.py`.
- Una plantilla con huecos entre corchetes (`[Cliente]`, `[€__]`, `[Verbo + beneficio 1]`) y una nota de orador en cada diapositiva que explica qué va ahí y por qué. Las notas son parte del entregable: así la siguiente propuesta la puede rellenar otra persona sin preguntar.
- Para cada cliente se duplica la plantilla y se rellena; la plantilla no se edita con datos de un cliente.

## Estructura (6 diapositivas, en este orden)

| # | Diapositiva | Qué cuenta | Regla |
|---|---|---|---|
| 1 | Portada | «Propuesta para [Cliente]», un titular de beneficio con el remate en el color de acento, logo y mes | El titular es lo que gana el cliente, **nunca el nombre del producto**. Si la empresa vende por pasos (un embudo de servicios), la portada los muestra y resalta el que se vende hoy |
| 2 | Producto | Qué se vende y para quién, en grande, con tres beneficios | Cada beneficio es verbo + lo que gana el cliente, con una línea de cómo. Los dolores que salieron en la reunión se cuentan como beneficio, nunca como resumen de lo que dijo el cliente |
| 3 | Propuesta | Precio grande, qué incluye en una línea, garantía o entregable, ficha de condiciones (alcance, duración, formato, qué incluye, adicionales) y las personas que lo hacen, con foto y bio corta | Precio y equipo juntos a propósito: si el precio parece alto, se ve a quién se paga. Bios verificadas antes de enviar, con su fuente y fecha en la nota |
| 4 | Programa | Temario o plan de trabajo en escalera | Cada bloque sube un nivel; el último, el más alto y destacado, resuelve el dolor principal del cliente |
| 5 | Siguientes pasos | «Dos decisiones» numeradas para arrancar y el contacto | Solo las decisiones que faltan (p. ej. fechas y firma) y el contacto como botones. Nada más |
| 6 | Y después | Opcional y **oculta** por defecto: el siguiente paso de la relación | Solo como visión y sin precio. Se muestra si el cliente ya pregunta por lo que viene después |

Primero qué se compra y cuánto cuesta; después el detalle del programa para quien lo quiera.

## Criterios de diseño

- Un ritmo de fondos: diapositivas de fondo neutro para contar y **fondo de acento a pantalla completa** para las dos que piden una decisión (precio y siguientes pasos). Comprueba con `contraste.py` qué tinta va sobre el acento.
- El motivo gráfico de la marca hace de viñeta, de marco de foto y de diagrama de pasos; no se añaden iconos genéricos.
- Una cifra o un titular grande por diapositiva; texto mínimo de 24 px a 1920×1080.
- Estilos compartidos en una hoja común (rótulo superior, pie con número de página, ficha de condiciones, escalera del programa) hecha con los tokens de la marca.

## Datos

- Nunca inventes precios, condiciones, bios, logos de clientes ni testimonios. Lo que no esté confirmado queda entre corchetes.
- Logo y fotos del equipo (cuadradas) son los reales de la marca; si faltan, deja el hueco marcado.
- El contacto de la diapositiva 5 sale del kit (los mismos datos que el one pager y la papelería).

## Entrega

- En el kit: grupo `Presentaciones`, `SIGLA-propuesta-plantilla_1920x1080.pdf` con todas las diapositivas, y el enlace al artifact de Slides editable en el README del grupo y en la sección «Papelería y presentación» del README de marca.
- Revisa cada diapositiva a ojo (Read del PNG) antes de entregar: nada cortado, huecos bien marcados y la diapositiva 6 oculta.
