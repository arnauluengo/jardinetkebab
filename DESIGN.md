# Diseño

Un kebab de plaza con carácter de bar de barrio: papel gris piedra, tinta granate y Lora con Nunito Sans. Sobrio, directo y apetitoso; la comida real manda.

## Paleta

- Fondo `#e2e2e2`, superficie `#d6d6d6`, tinta `#7d0c14`, tinta suave `#7a4a4e`.
- Acento y acción `#7d0c14`; texto sobre acento `#e2e2e2`.
- Inversa: fondo `#7d0c14`, tinta `#e2e2e2`, acento `#e2e2e2`.

## Tipografía

- Títulos: Lora 400, tracking -0.015em; h1 fluido hasta 48 px, h2 26–36 px, dirección como momento tipográfico.
- Texto: Nunito Sans 400/500/600; cuerpo 16–20 px, línea 1.5–1.55.

## Composición

- Móvil primero; hero a pantalla completa con foto y texto abajo.
- Secciones de una pantalla (dos en móvil para la carta): visita con dirección en grande y foto de pizza; carta con dos columnas de precios y dos fotos altas; local con texto y momento `picture-develops`; cierre con pedidos, barra de acciones fija en móvil y footer.
- Rejilla de 12 columnas, bordes al wrap, radios suaves (`--r-md`/`--r-lg`), sin sombras decorativas.

## Movimiento

- Entrada del hero al cargar, hover en botones/enlaces/fotos, un momento `picture-develops` en «El local». Nada se anima con el scroll ni se mueve bajo `prefers-reduced-motion`.

## Imágenes

- Fotos de platos, pizza, asador y cocina como stand-ins de Wikimedia Commons; todas con `data-source="stand-in"` y créditos en `credits.html`.
- Prioridad: sustituir por fotos propias del local (plato de kebab, pizza de 33 cm, terraza, fachada y asador).

## Componentes

- Botones `btn btn--primary` / `btn btn--secondary`, filas `.rows` para precios, `.hours` para horario, `table` no usada, tarjetas inexistentes. Footer `footer--visit` y barra `.actionbar`.
