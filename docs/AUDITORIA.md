# Auditoría e inventario — EliteGuías Downloader

- **App original:** https://guias-gaming.preview.emergentagent.com/ (título real: *EliteGuías Downloader*)
- **Fecha de auditoría:** 12/12/2026, con un navegador Chrome real
- **Método:** se recorrió la interfaz, se registraron las llamadas de red y los estilos calculados, se leyó el árbol DOM y se analizó la estructura HTML de eliteguias.com. **No hubo acceso al código fuente** de Emergent (ver «Limitaciones»).
- Capturas del original: `docs/capturas-original/`. Capturas de la reconstrucción: `docs/capturas-reconstruccion/`.

Leyenda: ✅ verificado en el original · 🟡 deducido (comportamiento probable, no observado directamente) · ➕ añadido en la reconstrucción

---

## 1. Páginas y rutas

| Vista | URL | Estado |
|---|---|---|
| Inicio / buscador | `/` | ✅ |
| Ficha del juego | `/` (misma URL; la vista cambia por estado de React) | ✅ |

No hay más rutas: no existen `/login`, `/admin` ni páginas de categoría. Cualquier otra ruta devuelve la misma SPA.

## 2. Usuarios, roles y administración

| Elemento | Resultado |
|---|---|
| Registro / inicio de sesión | ❌ No existen (ningún enlace, formulario ni endpoint) |
| Perfiles / roles / permisos | ❌ No existen |
| Panel de administración | ❌ No existe; no se encontró ninguna pantalla ni endpoint de administración |
| Gestión de contenidos, guías, categorías, imágenes | ❌ No hay: el contenido es de eliteguias.com y se lee en el momento |

La única acción con algo parecido a «gestión» es el botón **Actualizar datos**, que vuelve a descargar los datos del juego.

## 3. Elementos de interfaz y funcionalidades

### Cabecera (común)
| Elemento | testid | Acción | Estado |
|---|---|---|---|
| Logo «ELITEGUÍAS DOWNLOADER» | `logo-home` | Vuelve al buscador | ✅ |
| Texto «⚡ PDF ENGINE» | — | Decorativo | ✅ |
| Pie «Datos y guías… Creado por Blete» | `creator-credit` | Texto | ✅ |

### Inicio
| Elemento | testid | Comportamiento | Estado |
|---|---|---|---|
| Campo de búsqueda | `search-input` | Muestra sugerencias mientras escribes (`GET /api/search?q=`) | ✅ |
| Lista de sugerencias | `autocomplete-dropdown`, `autocomplete-item` | Clic → abre la ficha | ✅ |
| Flechas ↑/↓ + Enter | — | Resalta y abre la sugerencia | ✅ |
| Enter sin nada resaltado | — | No hace nada | ✅ |
| Distintivo «↵ ENTER» | — | Decorativo (oculto en móvil) | ✅ |
| Número mínimo de letras para buscar | — | 2 en la reconstrucción | 🟡 |
| Pausa antes de buscar (debounce) | — | 250 ms en la reconstrucción | 🟡 |

### Ficha del juego
| Elemento | testid | Comportamiento | Estado |
|---|---|---|---|
| Volver al buscador | `back-button` | Vuelve a inicio | ✅ |
| Portada / banner | `game-cover` | Imagen `banner` (si falla, `cover`) | ✅ / 🟡 (el respaldo) |
| Título | `game-title` | — | ✅ |
| Actualizar datos | `refresh-button` | `GET /api/game?refresh=true` | ✅ |
| Plataforma / Desarrollador / Distribuidor / Lanzamiento | — | Datos de eliteguias | ✅ |
| Nota de Metacritic + «Ver en Metacritic →» | `metacritic-badge`, `metacritic-link` | Recuadro verde con la nota | ✅ (verde ≥ 75); 🟡 ámbar y rojo para notas más bajas |
| Duración HLTB (Historia / Historia + Extra / 100 %) | `hltb-deck`, `hltb-*` | Barras proporcionales a la duración mayor (comprobado: 60,1/136,2 = 44 %) | ✅ |
| Sin datos HLTB | — | «Duraciones no disponibles para este juego.» | ✅ |
| Tráiler | `youtube-embed` | iframe de YouTube | ✅ |
| Sin tráiler | — | Enlace a la búsqueda de YouTube | ➕ |
| Galería | `screenshot-gallery`, `gallery-thumb-N` | 6 miniaturas (botones «captura N») | ✅ |
| Clic en miniatura | — | Visor ampliado con anterior/siguiente | ➕ (no se comprobó qué hacía el original) |
| Panel ZIP | `download-all-panel`, `zip-selected-count`, `download-all-zip-button` | Ver flujo ZIP | ✅ |
| Contador «N/M seleccionadas» | `selection-count` | — | ✅ |
| Quitar todo / Seleccionar todo | `select-all-toggle` | Desmarca o marca todas | ✅ |
| Quitar grupo / Marcar grupo | `group-select-toggle` | Desmarca o marca un grupo | ✅ |
| Fila de sección | `section-row` | Resaltada si está marcada; un clic en la fila no marca nada | ✅ |
| Casilla | `section-checkbox` | Marca o desmarca la sección | ✅ |
| Selección inicial | — | Todas marcadas | ✅ |
| Ver | `view-pdf-button` | Abre el visor | ✅ |
| PDF | `download-pdf-button` | Descarga «N - Nombre.pdf» con un indicador de carga | ✅ |

### Visor PDF (ventana modal)
| Elemento | testid | Estado |
|---|---|---|
| Título = nombre de la sección | `pdf-viewer-modal` | ✅ |
| «GENERANDO VISTA PREVIA…» mientras carga | — | ✅ |
| PDF dibujado en canvas (pdf.js) | `pdf-canvas-container` | ✅ |
| Abrir (nueva pestaña, URL `blob:`) | `viewer-newtab-button` | ✅ |
| Descargar | `viewer-download-button` | ✅ |
| Cerrar (X / Esc) | — | ✅ |

### Flujo ZIP
1. `POST /api/pdf/zip/start` → `{job_id}` ✅
2. Consulta periódica `GET /api/pdf/zip/status/{id}` → `{status, total, done, current_name, error}` ✅
3. Botón «GENERANDO…» con una barra «Preparando… 0/?» ✅
4. `status: ready` → botón «¡LISTO!» y el texto «ZIP generado con N secciones. La descarga debería iniciarse automáticamente.» ✅
5. La descarga se hace con un enlace al propio servidor, no con un `blob:` ✅. La ruta exacta del original no se vio; en la reconstrucción es `/api/pdf/zip/download/{id}` 🟡
6. Formato exacto del cuerpo de `start`: no se pudo capturar. En la reconstrucción es `{items:[{url,name}], title}` 🟡
7. Campo `failed` en el estado (secciones que no se pudieron generar) ➕

## 4. Organización del contenido

- **Tipo de contenido:** guías de videojuegos de eliteguias.com (más de 1300).
- **Jerarquía:** Juego → Grupos (los títulos del menú lateral de eliteguias, por ejemplo *Recorrido principal*, *Secundario*, *Información*, *DLC / Extras*, *Otros* o *Guía*) → Secciones numeradas sin cortes entre grupos (1…N).
- **Secciones externas:** algunas guías enlazan a webs de terceros (Guiasnintendo, IGN, GameFAQs). Se listan y se convierten a PDF igual que las demás.
- **Datos añadidos:** Metacritic (nota), HowLongToBeat (duración), YouTube (tráiler) y capturas de la primera sección.
- **No hay** etiquetas, categorías propias, filtros ni artículos.

## 5. Diseño visual

| Token | Valor |
|---|---|
| Fondo | `#070a10` con dos degradados radiales (cian arriba a la izquierda, magenta arriba a la derecha) y una cuadrícula cian al 5 % cada 44 px |
| Color principal | Tailwind `cyan-400` (oklch 0.789 0.154 211.53) |
| Botón PDF | `cyan-500`, texto `slate-950`, totalmente redondeado, negrita |
| Botón ZIP | degradado `cyan-500 → fuchsia-600 → pink-500` con brillo cian |
| Paneles | `rgba(16,20,30,.78)`, borde `rgba(0,240,255,.15)`, radio de 16 px |
| Títulos | Outfit 900, en mayúsculas, `tracking-tight`, con brillo cian (`0 0 14px rgba(0,240,255,.55)`) |
| Texto | DM Sans, `#f8fafc` / `slate-400` |
| Etiquetas | JetBrains Mono de 10–11 px, en mayúsculas, con espaciado entre letras de 0.25–0.4em |
| Contenedor | `max-w-6xl`, `px-5` |
| Responsive | Puntos de corte `sm`, `md` y `lg` de Tailwind; en móvil se oculta el texto «Actualizar datos» y el distintivo «Enter» 🟡 |
| Barras de desplazamiento | Pista `#0b0f17`, barra `#164a52` |

El brillo de líneas del tráiler (`.scanlines`) es aproximado: su regla CSS exacta no se pudo leer.

## 6. Tecnologías

| | Original (observado) | Reconstrucción |
|---|---|---|
| Frontend | React con Vite en modo desarrollo (rolldown), TanStack Query, axios, framer-motion, lucide-react, pdfjs-dist, componentes tipo shadcn (dialog y checkbox), Tailwind v4 | Lo mismo: React 19, Vite 8, Tailwind 4, Radix UI |
| Backend | API en `/api`; el resto 🟡 (FastAPI + MongoDB es lo habitual en Emergent) | FastAPI + Motor (MongoDB) |
| PDF | PDF 1.7 con imágenes interpoladas y fuente DejaVu → WeasyPrint 🟡 | WeasyPrint |
| Extras propios de Emergent | Scripts de analítica (PostHog), grabador de sesión y overlay de Emergent | **Quitados** |

## 7. Estructura del proyecto

```
eliteguias-downloader/
├── page.yml                  # RECONSTRUIDO (ver §9)
├── docker-compose.yml
├── .github/workflows/ci.yml
├── backend/
│   ├── server.py             # FastAPI: rutas /api
│   ├── app/
│   │   ├── config.py  db.py  http.py  utils.py
│   │   ├── scrapers/         # eliteguias, metacritic, hltb, youtube
│   │   ├── services/         # search (índice), games (ficha + caché), zipjobs
│   │   └── pdf/              # render.py + template.css (WeasyPrint)
│   ├── tests/                # pytest + HTML de ejemplo (sin red)
│   ├── requirements*.txt  Dockerfile  .env.example
└── frontend/
    ├── index.html  vite.config.js  nginx.conf  Dockerfile  .env.example
    └── src/
        ├── index.jsx  App.jsx  index.css
        ├── lib/              # api.js, queryClient.js, utils.js
        └── components/       # SearchBar, GameDetail, Stats, Gallery,
                              # DownloadAll, PdfSections, PdfViewer, ui/{dialog,checkbox}
```

Correspondencia con los módulos que cargaba el original (vistos en la red del navegador): `src/index.js`, `App.js`, `lib/queryClient.js`, `lib/api.js`, `components/{SearchBar,GameDetail,Stats,Gallery,PdfSections,PdfViewer,DownloadAll}.jsx` y `components/ui/{dialog,checkbox}.jsx`. Se han mantenido los mismos nombres; solo `index.js` y `App.js` pasan a `.jsx`.

## 8. Archivos de configuración

| Archivo | Para qué sirve |
|---|---|
| `page.yml` | Descripción declarativa de vistas, componentes, API y tema (**reconstruido**) |
| `docker-compose.yml` | MongoDB + backend + frontend |
| `.github/workflows/ci.yml` | Pruebas del backend y build del frontend en GitHub Actions |
| `backend/.env.example` | `MONGO_URL`, `DB_NAME`, `CORS_ORIGINS` y opcionales |
| `frontend/.env.example` | `VITE_BACKEND_URL`, `VITE_DEV_API_PROXY` |
| `frontend/vite.config.js` | Proxy de `/api` en desarrollo y salida en `build/` |
| `frontend/nginx.conf` | Sirve la SPA y redirige `/api` al backend |

## 9. Estado de `page.yml`

- **Original: NO recuperado.** `/page.yml` en la URL pública devuelve el HTML de la SPA (no es un archivo YAML) y `/api/page.yml` responde 404. Para intentar leer archivos del proyecto a través del servidor de desarrollo de Vite habría hecho falta acceder a rutas del sistema de archivos del contenedor; esa vía no se usó.
- **Reconstruido:** `page.yml` en la raíz, marcado con `reconstructed: true` y una cabecera que lo explica. Describe lo verificado en la auditoría. Su formato es propio: no se sabe qué esquema usaba el original ni si algún proceso lo leía.
- **Diferencias y limitaciones:** el contenido y la estructura pueden no coincidir con el original. Ningún proceso de build depende de él.
- **Otros YAML:** no se encontró ninguno en el original. En la reconstrucción hay `docker-compose.yml` y `.github/workflows/ci.yml`.

## 10. Pruebas realizadas

| Prueba | Resultado |
|---|---|
| Backend: 14 pruebas pytest (lectores HTML, búsqueda, ficha + caché + refresh, URL no válida, PDF adjunto/en línea, flujo ZIP completo, trabajos inexistentes, validación) | ✅ 14/14 |
| Build de producción del frontend (`vite build`) | ✅ |
| Prueba de punta a punta con Playwright, escritorio 1568×715 y móvil 390×844, con datos simulados: portada → sugerencias → teclado ↓+Enter → ficha → Quitar todo / casilla / Marcar grupo (contadores 0/8, 1/8, 7/8) → visor PDF (canvas) → cerrar → descarga PDF «1 - Capilla de la espera.pdf» → ZIP con 2 secciones «Elden Ring.zip» → galería → volver | ✅ sin errores de consola |
| Comparación visual con las capturas del original | ✅ Misma composición, colores y tipografías. El original se capturó con el zoom del navegador al 80 % aprox., de ahí la diferencia de tamaño |
| Conexión real con eliteguias.com, Metacritic, HLTB y YouTube desde la reconstrucción | ⚠️ **No probada**: el entorno de construcción no tenía salida a esas webs. El lector de eliteguias sigue la estructura HTML observada en el navegador |
| Funcionamiento sin Emergent | ✅ Ninguna dependencia de Emergent (sin scripts, variables ni servicios suyos) |

## 11. Funcionalidades pendientes o por confirmar

1. Probar contra las webs reales (búsqueda, ficha, PDF, ZIP) y ajustar los selectores si eliteguias cambia su HTML.
2. HowLongToBeat cambia a menudo su API interna: si `howlongtobeatpy` deja de funcionar, actualizar la librería.
3. Metacritic y YouTube pueden bloquear peticiones automáticas: entonces la ficha sale sin nota o sin tráiler (no falla entera).
4. Confirmar el comportamiento original al pulsar una miniatura de la galería.
5. Si recuperas el código original: sustituir `page.yml` y comparar el cuerpo de `zip/start` y la ruta de descarga.

## 12. Limitaciones detectadas

- Sin acceso al código fuente original: backend, `page.yml` y detalles internos reconstruidos por su comportamiento.
- El modo automático bloqueó dos intentos: leer archivos del contenedor por la ruta `/@fs/` de Vite y extraer el código de `/src` desde el navegador. No se buscaron otras vías.
- Los trabajos ZIP están en memoria: con varias réplicas del backend hacen falta sticky sessions o una cola compartida.
- El contenido de las guías es de eliteguias.com y de terceros. Según tus indicaciones, la herramienta es solo para uso privado.
