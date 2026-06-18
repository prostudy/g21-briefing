# Briefing matutino g21 — Configuración en Claude Cowork

Sistema automático que cada mañana investiga noticias y trending topics, los publica en una página web (URL fija + historial por fecha) y avisa a los editores por correo. Las fuentes son configurables editando un solo archivo.

---

## Cómo funciona (flujo diario)

1. Cowork dispara la tarea programada en la mañana (días laborables).
2. Lee `fuentes.md` del repositorio: medios fijos + temas + clientes + ajustes.
3. Busca en la web las noticias de las últimas 24 h sobre esos medios y temas.
4. Selecciona y redacta: título, descripción, temas relevantes y fuentes.
5. Rellena la plantilla HTML y escribe `index.html` (URL fija) + `archivo/AAAA-MM-DD.html` (historial).
6. Hace `git push`; GitHub Pages se actualiza solo en 1–2 minutos.
7. Envía el correo a los editores con el resumen y los enlaces.

> Recordatorio: Cowork solo ejecuta tareas programadas mientras el equipo está encendido y la app de Claude Desktop abierta. Para "cada mañana" confiable, deja un equipo prendido con la app abierta (o más adelante migra a Hermes en un servidor).

---

## Parte 1 — Setup único (una sola vez, en un computador)

1. **Crea un repositorio en GitHub** llamado `g21-briefing` (puede ser privado si el equipo tiene plan que lo permita en Pages; si no, público).
2. **Activa GitHub Pages**: en el repo → Settings → Pages → Source: `main` / carpeta `/root`. Tu URL fija quedará así:
   `https://TU-USUARIO.github.io/g21-briefing/`
3. **Crea estos archivos** en el repo (contenido más abajo): `fuentes.md`, `plantilla.html`, `index.html` (de arranque), `archivo/index.html`.
4. **Clona el repo en el equipo donde correrá Cowork**, por ejemplo en `~/g21-briefing`, y configura el acceso de git para poder hacer `push` sin pedir contraseña (lo más simple: instala GitHub CLI y corre `gh auth login`, o configura un Personal Access Token).
5. **Confirma que Gmail está conectado en Cowork** (ya lo está) para el envío del correo.

> Alternativa a GitHub Pages: Netlify conectado al mismo repo funciona igual; el push despliega automáticamente. Las instrucciones de Cowork no cambian.

---

## Parte 2 — Archivo de fuentes configurable: `fuentes.md`

Este es el único archivo que los editores tocan para cambiar qué se monitorea. Se edita desde el navegador en GitHub (botón del lápiz → Commit). Formato sencillo a propósito, para no romper nada:

```markdown
# Configuración de fuentes — Briefing g21
# Edita y guarda (commit). El próximo briefing toma los cambios.

## Medios fijos (se revisan siempre)
- Nombre del medio — https://sitio1.com
- Nombre del medio — https://sitio2.com

## Temas / palabras clave (búsqueda abierta)
- [tema 1]
- [tema 2]
- [tema 3]

## Clientes / marcas a vigilar
- [cliente A]
- [cliente B]

## Ajustes
- idioma: español
- region: [país]
- max_temas: 6
- ventana_horas: 24
```

---

## Parte 3 — Plantilla HTML: `plantilla.html`

Mantiene un diseño consistente cada día. Cowork rellena el contenido y conserva el estilo.

```html
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>{{TITULO}}</title>
<style>
  :root { --tinta:#1a1a1a; --suave:#666; --linea:#e5e5e5; --acento:#0b5; }
  * { box-sizing: border-box; }
  body { margin:0; font-family: Georgia, 'Times New Roman', serif; color:var(--tinta);
         line-height:1.6; background:#fafafa; }
  .wrap { max-width:720px; margin:0 auto; padding:48px 20px; }
  .marca { font:600 13px/1 -apple-system,Segoe UI,sans-serif; letter-spacing:.12em;
           text-transform:uppercase; color:var(--acento); }
  h1 { font-size:30px; line-height:1.2; margin:8px 0 4px; }
  .fecha { color:var(--suave); font-size:14px; font-family:-apple-system,Segoe UI,sans-serif; }
  .desc { font-size:18px; color:#333; margin:20px 0 32px; padding-bottom:24px;
          border-bottom:1px solid var(--linea); }
  .tema { margin:0 0 28px; }
  .tema h2 { font-size:21px; margin:0 0 6px; }
  .tema p { margin:6px 0; }
  .porque { font-family:-apple-system,Segoe UI,sans-serif; font-size:14px; color:var(--suave); }
  .tema a { color:var(--acento); text-decoration:none; font-size:14px;
            font-family:-apple-system,Segoe UI,sans-serif; }
  .fuentes { margin-top:40px; padding-top:24px; border-top:1px solid var(--linea);
             font-family:-apple-system,Segoe UI,sans-serif; font-size:14px; }
  .fuentes h3 { font-size:13px; letter-spacing:.08em; text-transform:uppercase; color:var(--suave); }
  .fuentes ul { padding-left:18px; } .fuentes a { color:var(--acento); }
  .pie { margin-top:32px; font:13px/1.5 -apple-system,Segoe UI,sans-serif; color:var(--suave); }
  .pie a { color:var(--acento); }
</style>
</head>
<body>
  <div class="wrap">
    <div class="marca">g21 comunicación · Briefing diario</div>
    <h1>{{TITULO}}</h1>
    <div class="fecha">{{FECHA}}</div>
    <p class="desc">{{DESCRIPCION}}</p>

    <!-- {{TEMAS}} : por cada tema, un bloque como este -->
    <!--
    <div class="tema">
      <h2>Titular del tema</h2>
      <p>Resumen de 2-3 frases.</p>
      <p class="porque"><strong>Por qué le importa a g21:</strong> ...</p>
      <a href="URL">Fuente ↗</a>
    </div>
    -->
    {{TEMAS}}

    <div class="fuentes">
      <h3>Fuentes consultadas</h3>
      <!-- {{FUENTES}} : lista <li><a href="URL">Medio</a></li> -->
      <ul>{{FUENTES}}</ul>
    </div>

    <div class="pie">
      Generado automáticamente · <a href="archivo/">Ver historial</a>
    </div>
  </div>
</body>
</html>
```

`index.html` de arranque: pega lo mismo con un texto provisional ("Aún sin briefing").
`archivo/index.html`: una página simple con `<h1>Historial de briefings</h1>` y una `<ul></ul>` vacía donde se irán agregando los enlaces por fecha.

---

## Parte 4 — La tarea programada en Cowork

En Cowork, abre una tarea nueva, escribe `/schedule`, elige cadencia **días de semana** a la hora deseada (ej. 7:00 a. m.) y pega estas instrucciones como prompt:

```
Eres el editor de monitoreo de g21 comunicación. Esta tarea corre cada mañana
y produce el briefing diario para los editores. Trabaja en la carpeta ~/g21-briefing.

PASO 1 — Configuración:
Lee ~/g21-briefing/fuentes.md y extrae: medios fijos, temas/palabras clave,
clientes a vigilar y los ajustes (idioma, region, max_temas, ventana_horas).

PASO 2 — Investigar:
Busca en la web noticias publicadas dentro de la ventana indicada (por defecto
últimas 24 h). Cubre (a) los medios fijos y (b) los temas/palabras clave y clientes.
Prioriza lo más relevante y lo que esté escalando (trending). Cada nota debe ser
reciente y de fuente identificable y verificable.

PASO 3 — Seleccionar y redactar (en el idioma configurado):
Elige hasta max_temas (por defecto 6) los temas más relevantes para g21. Descarta
relleno y duplicados. Genera:
- TÍTULO del briefing del día (claro, incluye la fecha).
- DESCRIPCIÓN: 1-2 frases con el panorama general del día.
- TEMAS RELEVANTES: por cada uno → titular, resumen de 2-3 frases, una línea
  "Por qué le importa a g21", y el enlace a la fuente.
- FUENTES CONSULTADAS: lista de las fuentes específicas usadas (medio + enlace).

PASO 4 — Publicar:
Usa ~/g21-briefing/plantilla.html como base, respetando su estilo. Rellena
{{TITULO}}, {{FECHA}}, {{DESCRIPCION}}, {{TEMAS}} (un bloque .tema por tema) y
{{FUENTES}} (un <li> por fuente).
- Sobrescribe ~/g21-briefing/index.html con el briefing de hoy.
- Crea ~/g21-briefing/archivo/AAAA-MM-DD.html con el mismo contenido (fecha de hoy);
  ajusta las rutas relativas (la plantilla usa ../ para recursos si aplica).
- Edita ~/g21-briefing/archivo/index.html y agrega AL INICIO de la lista un enlace
  al briefing de hoy: fecha + título, apuntando a AAAA-MM-DD.html.

PASO 5 — Desplegar (terminal, dentro de ~/g21-briefing):
  git add -A
  git commit -m "Briefing AAAA-MM-DD"
  git push
GitHub Pages se actualiza solo en 1-2 minutos.

PASO 6 — Avisar a los editores:
Envía un correo por Gmail a: [editor1@g21.com, editor2@g21.com]
- Asunto: "Briefing g21 — AAAA-MM-DD"
- Cuerpo: la DESCRIPCIÓN, la lista de TÍTULOS de los temas, y dos enlaces:
  la página fija (https://TU-USUARIO.github.io/g21-briefing/) y el del día
  (https://TU-USUARIO.github.io/g21-briefing/archivo/AAAA-MM-DD.html).

Si no encuentras nada relevante, publica igual una página indicando "Sin temas
destacados hoy" y envía el correo igual, breve. Nunca inventes noticias ni fuentes.
```

---

## Parte 5 — Cómo configurar las fuentes (para los editores)

1. Entra al repo en GitHub → abre `fuentes.md` → botón del lápiz (editar).
2. Agrega o quita medios, temas o clientes. Guarda con "Commit changes".
3. El siguiente briefing ya usará la nueva configuración. No hay que tocar nada más.

---

## Lo que falta definir (rellenar antes de activarlo)

- **Sectores, clientes y medios** que siguen los editores → van en `fuentes.md`.
- **País / región** e idioma → en la sección Ajustes de `fuentes.md`.
- **Correos de los editores** → en el PASO 6 del prompt.
- **Tu usuario/repo de GitHub** → en las URLs del PASO 6 y en Pages.
- **Hora exacta** del envío → al crear la tarea con `/schedule`.
```
