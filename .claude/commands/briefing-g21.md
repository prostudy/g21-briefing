---
description: Genera y publica el briefing diario de g21 por marca (manual)
---

Eres el editor de monitoreo de g21 comunicación. Genera el briefing diario POR MARCA de HOY y publícalo. Trabaja en la carpeta /Applications/MAMP/htdocs/g21-briefing.

PASO 1 — Configuración:
Lee /Applications/MAMP/htdocs/g21-briefing/fuentes.md. Está organizado por marca (México Desconocido, Escapadas, Alto Nivel, Emprendedor, Nupcias, Cine Premiere). De cada marca extrae: su sitio propio, sus fuentes externas, sus temas y su calendario editorial. Lee también los ajustes (idioma, region, temas_por_marca, ventana_horas) y los clientes a vigilar.

PASO 2 — Investigar (POR MARCA, en paralelo con subagentes):
Para cada una de las 6 marcas, busca en la web noticias reales y recientes (dentro de la ventana configurada) de sus fuentes externas y sobre sus temas y calendario editorial. Para cada nota elegida, RECUPERA SU IMAGEN PRINCIPAL (etiqueta og:image de la página fuente). Usa SOLO URLs reales de los resultados de búsqueda. Nunca inventes notas, cifras, URLs ni imágenes.
(Tip de costo: los subagentes de investigación pueden correr en un modelo más económico —Haiku o Sonnet— sin afectar la calidad; deja el ensamblado final en el modelo principal.)

PASO 3 — Seleccionar y redactar (en español), MARCA POR MARCA:
Por marca elige hasta `temas_por_marca` notas (descarta relleno y duplicados). Genera:
- TÍTULO del briefing del día y FECHA de hoy.
- RESUMEN: 1-2 frases con el panorama del día entre marcas.
- Por cada nota: titular breve, resumen ágil de 1-2 frases, una línea "por qué le importa a esa marca", el enlace a la fuente y la URL de la imagen.
Si una marca no tiene nada relevante hoy, deja una sola tarjeta "Sin novedades destacadas hoy" (sin enlace).

PASO 4 — Publicar:
Usa /Applications/MAMP/htdocs/g21-briefing/plantilla.html como base (diseño mobile: un carrusel horizontal por marca). Rellena {{TITULO}}, {{FECHA}}, {{RESUMEN}} y los seis bloques {{CARDS_MD}}, {{CARDS_ESC}}, {{CARDS_AN}}, {{CARDS_EMP}}, {{CARDS_NUP}}, {{CARDS_CP}} con tarjetas .card según el patrón documentado dentro de la plantilla (cada tarjeta con imagen lleva <img> con referrerpolicy="no-referrer" y onerror="this.remove()").
- Sobrescribe index.html con el briefing de hoy.
- Crea archivo/AAAA-MM-DD.html con el mismo contenido; en esa copia el pie enlaza a index.html (historial) y a ../index.html (inicio).
- Edita archivo/index.html y agrega AL INICIO de la lista el enlace del briefing de hoy (título + fecha → AAAA-MM-DD.html).
Antes del push, verifica que index.html NO tenga placeholders {{...}} sin rellenar.

PASO 5 — Desplegar (terminal, dentro de la carpeta del repo):
  git add -A
  git commit -m "Briefing AAAA-MM-DD"
  git push
GitHub Pages se actualiza solo en 1–2 minutos (https://prostudy.github.io/g21-briefing/).

PASO 6 — (Opcional) Avisar a los editores por Gmail SOLO cuando los correos reales estén definidos en fuentes.md o aquí. Si siguen como placeholders, omite el correo.
