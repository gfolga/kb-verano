# Wiki schema

Este repo implementa el patrón de wiki mantenida por LLM descrito por Karpathy
(https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f): en vez de
recuperar fragmentos en cada consulta, el LLM construye y mantiene una wiki
persistente e interconectada a partir de las fuentes crudas.

Este repo es el **plan de verano** de los hijos de Gustavo: actividades fuera de
pantalla (percusión, entrenamiento, surf, lecturas, programación) para que no
pasen todo el tiempo conectados. Es privado, hermano de `../kb-training` y
`../health-kb`.

**Frontera con `health-kb`**: los datos clínicos viven solo en `../health-kb`.
Acá se resume en una línea la restricción que afecta a una actividad, con un
link relativo a la página de salud correspondiente.

## Estructura

- `raw/chat/YYYY-MM-DD.md` — mensajes de Gustavo tal como los escribió, un
  archivo por día, append-only. Es la fuente de verdad de lo que se decidió.
- `raw/assets/` — folletos, precios o capturas de escuelas y clases (cuando haya).
- `wiki/index.md` — catálogo de páginas, una línea cada una, por categoría.
- `wiki/log.md` — registro cronológico, **la entrada más nueva arriba**.
- `wiki/entities/` — una página por persona (`<nombre>-perfil.md`) y una por
  actividad (`<actividad>.md`).
- `wiki/concepts/` — síntesis vivas, como el plan de verano y su estructura semanal.
- `wiki/comparisons/` — opciones comparadas (escuelas, precios) cuando haya.

## Convenciones

- Archivos en `kebab-case.md`, sin fechas en el nombre (la fecha va en el contenido y en `log.md`).
- Links entre páginas con rutas relativas de Markdown: `[texto](../entities/tabata.md)`.
- Frontmatter mínimo en cada página:

  ```markdown
  ---
  title: Título legible
  type: entity | concept | comparison
  sources: [raw/chat/2026-11-29.md]
  updated: YYYY-MM-DD
  ---
  ```

- Estado de cada actividad: `propuesta` (idea sin confirmar), `pendiente de búsqueda`
  o `confirmada` (con fecha, lugar y precio). No presentar una opción como confirmada
  sin datos de una fuente.
- Lo que no viene de una fuente se marca `(supuesto)`.
- Idioma: español rioplatense.

## Workflows

### Ingest (una decisión o idea nueva)

1. Guardar el mensaje en `raw/chat/YYYY-MM-DD.md` (append).
2. Actualizar la página de la actividad en `wiki/entities/` y el plan en
   `wiki/concepts/plan-verano-andres.md`.
3. Agregar o actualizar la línea en `wiki/index.md`.
4. Agregar una línea arriba en `wiki/log.md`:
   `## [YYYY-MM-DD] ingest | <resumen>`.

### Query (responder una pregunta)

1. Buscar en `wiki/` (no en `raw/`, salvo para verificar un dato).
2. Responder citando las páginas usadas.
3. Log: `## [YYYY-MM-DD] query | <pregunta resumida>`.

### Lint

Buscar pendientes sin fecha, actividades sin estado, páginas huérfanas y
contradicciones entre el plan, las actividades y `health-kb`.
Log: `## [YYYY-MM-DD] lint | <hallazgos>`.

## Escala

Un verano y un puñado de actividades, sin herramientas extra. Si el plan se
repite cada año, crear una página por temporada en `wiki/concepts/`.
