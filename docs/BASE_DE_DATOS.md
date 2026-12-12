# Base de datos (MongoDB)

La aplicación usa MongoDB como **caché**: no guarda datos de usuarios (no hay usuarios). Si se borra la base de datos, todo se vuelve a descargar de las fuentes la siguiente vez que se pida.

Conexión: variables `MONGO_URL` y `DB_NAME` (ver `backend/.env.example`).
No hay migraciones: las colecciones se crean solas y los índices se crean al arrancar (`app/db.py → ensure_indexes`).

## Colección `guides_index`

Índice de todas las guías de eliteguias.com. Se construye leyendo las 27 páginas por letra (`/guias/0/guias_0.php` … `/guias/z/guias_z.php`) y se renueva cada `INDEX_TTL_HOURS` horas (168 por defecto), en segundo plano.

| Campo | Tipo | Ejemplo |
|---|---|---|
| `name` | string | `"Elden Ring"` |
| `url` | string | `"https://www.eliteguias.com/guias/e/er/elden-ring.php"` |
| `slug` | string | `"elden-ring"` |
| `norm` | string | `"elden ring"` (minúsculas, sin acentos; se usa para buscar) |
| `indexed_at` | string ISO-8601 | `"2026-12-12T11:00:00+00:00"` |

Índices: `slug`, `norm`.

## Colección `games`

Ficha de cada juego consultado. Es exactamente lo que devuelve `GET /api/game`.

| Campo | Tipo | Origen |
|---|---|---|
| `url` (único) | string | URL de la guía |
| `slug`, `title` | string | eliteguias |
| `platform`, `developer`, `publisher`, `release` | string \| null | eliteguias (`p.gtext b`) |
| `banner` | string | primera imagen de `#guias` |
| `cover` | string | `/img/portada/<slug>.jpg` |
| `sections` | array | menú `#derg` → `[{group, items:[{index, name, url, filename}]}]` |
| `screenshots` | array de string | imágenes `/img/juegos/…` de la primera sección (máx. 8) |
| `metacritic_score` | int \| null | Metacritic (JSON-LD `aggregateRating`) |
| `metacritic_link` | string \| null | `https://www.metacritic.com/game/<slug>/` |
| `hltb` | objeto \| null | `{main, main_extra, completionist, name}` en horas |
| `youtube_embed` | string \| null | `https://www.youtube.com/embed/<id>` |
| `youtube_link` | string | búsqueda en YouTube |
| `cached_at` | string ISO-8601 | fecha de la última descarga |

`refresh=true` vuelve a descargar todo y sustituye el documento.

## Colección `meta`

Un documento `{_id: "guides_index", updated_at, count}` con la fecha y el tamaño del índice.

## Trabajos ZIP

No se guardan en MongoDB: viven en memoria del proceso y el archivo en `ZIP_WORKDIR`, y se borran a los `ZIP_TTL_MINUTES` minutos. Si se ejecutan varias réplicas del backend, hay que fijar cada sesión a una réplica (sticky sessions) o pasar los trabajos a una cola compartida.
