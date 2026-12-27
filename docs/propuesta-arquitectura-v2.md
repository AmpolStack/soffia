# Propuesta de migración a soffia v2

> Documento de diseño. No cambia código todavía. Describe el estado actual, la arquitectura objetivo, los flujos propuestos y las tecnologías recomendadas para: sesiones de estudio reales, contenido distribuido por fragmentos, base de datos formal (sin meter todo el contenido en ella), organización por carpetas/etiquetas, perfiles de estilo para el MCP y edición directa en la app.

## 0. Resumen

El soffia actual funciona bien con el modelo **"muchos decks pequeños, generados de una vez, solo lectura en la app"**. La forma de estudiar de la usuaria es la contraria: **un deck enorme por materia, ampliado en sesiones sucesivas** con ayuda de un agente. Eso choca con cuatro decisiones de la arquitectura actual:

| Pieza actual | Por qué no escala al deck grande |
| --- | --- |
| Un deck = un Markdown entero en memoria | Se descarga, parsea y renderiza completo aunque solo se lea una sección |
| MCP sin estado que solo escribe `.md` a disco | No ve la biblioteca, no edita, exige reemitir el deck completo en cada llamada |
| Progreso = un JSON por deck | Techo de 256 KB en nube; sesiones dentro del mismo JSON; no hay cola entre decks |
| Organización = tags planos con filtro OR | No hay carpetas ni distinción entre materia y etiqueta transversal |
| Estilo = texto fijo del repo | No hay forma de personalizar el tono/estructura por materia |

### Decisiones propuestas (recomendadas)

1. **Base de datos formal**: PostgreSQL gestionado (Neon free) para metadatos, jerarquía, manifiesto de fragmentos, ítems de estudio, estado SRS, sesiones, perfiles de estilo y tokens.
2. **Contenido grande fuera de la base**: cuerpos de secciones (`chunks`) e imágenes en Cloudflare R2, direccionados por hash e inmutables. La base solo guarda la referencia y el índice.
3. **Deck = manifiesto + fragmentos**: portada/frontmatter, un fragmento de introducción (`lead`) y un fragmento por cada sección `H2` (con sus `H3` dentro). El lector y el editor cargan solo lo que necesitan.
4. **Fuente de verdad única en el servidor**; el navegador pasa a ser caché (IndexedDB + Cache Storage). Solo escriben la app y el MCP, ambos a través de la API.
5. **MCP v2 como cliente autenticado de la API**: lee la biblioteca, edita sección por sección, abre y cierra *sesiones de edición* atómicas y valida antes de confirmar.
6. **Sesiones de estudio reales**: alcance deck / carpeta / etiqueta / todo; cola construida en servidor; reanudables; cada respuesta queda como evento.
7. **Organización**: carpetas planas de un nivel (la materia) + etiquetas transversales que se conservan; filtros de carpeta y etiqueta excluyentes.
8. **Estilo personalizado**: perfiles editables en una sección propia de la app, con alcance global / carpeta / deck, que el MCP inyecta en su contexto antes de escribir.
9. **Edición en la app**: vista dividida Markdown fuente ↔ vista previa (CodeMirror 6 + el render actual) y panel de propiedades del deck.

---

## 1. Estado actual

### 1.1 Piezas

| Capa | Hoy | Archivos clave |
| --- | --- | --- |
| Frontend | React 19 + Vite + TS; lector, estudio y biblioteca | `src/App.tsx`, `src/contexts/DeckContext.tsx`, `src/components/**` |
| Almacén local | IndexedDB `soffia` v1: `decks`, `progress`, `settings` | `src/lib/storage/{db,decks,progress}.ts` |
| Ajustes | `localStorage` (`tema`, `resaltado`, `tamaño`, `reducir movimiento`) | `src/lib/storage/settings.ts` |
| Formato | Markdown + frontmatter + bloques `:::`; parser y renderer propios | `src/lib/format/{parse,renderMarkdown}.ts` |
| Validador | Script Node sin dependencias | `skill/soffia/scripts/validate.mjs` |
| MCP | Servidor stdio stateless; 7 herramientas; sin acceso a la app | `mcp/soffia-server.mjs` |
| Nube | API .NET 9 (Render) + R2 (objetos) + proxy Pages | `server/Soffia.Api/Program.cs`, `server/Soffia.Api/Storage/DeckStore.cs` |

### 1.2 Flujo actual: crear contenido (MCP) e importar

```mermaid
flowchart LR
  LLM["Modelo (cliente MCP)"] -->|"stdio"| MCP["soffia-server.mjs"]
  MCP -->|"lee guía, schema y validador"| REPO["Repo: mcp/, skill/"]
  LLM -->|"emite el deck COMPLETO en una tool call"| MCP
  MCP -->|"escribe .md a disco"| DISK["~/Downloads/soffia/soffia-slug-xxxx.md"]
  DISK -->|"importación manual"| UI["App React"]
  UI -->|"parseDocument(texto completo)"| IDB[("IndexedDB decks: markdown + blobs")]
  UI -->|"modo nube: POST /decks/import"| API["API .NET 9"]
  API --> R2[("R2: markdown, assets, index.json")]
```

### 1.3 Flujo actual: lectura, estudio y progreso

```mermaid
sequenceDiagram
  participant U as Usuaria
  participant A as App React
  participant S as Almacén (IndexedDB o API/R2)
  U->>A: Abre /deck/:id
  A->>S: getDeck(id)
  S-->>A: DeckRecord completo: Markdown entero + blobs
  A->>A: parseDocument(markdown entero)
  A->>A: renderiza todas las secciones y bloques
  A->>S: loadProgress(id)
  S-->>A: DeckProgress completo (hasta 100 sesiones incluidas)
  U->>A: Responde quiz / valora tarjeta
  A->>S: saveProgress(objeto completo)
  Note over S: Nube: PUT /api/progress/:id con el JSON entero, límite 256 KB
```

### 1.4 Limitaciones concretas (con evidencia)

| Tema | Evidencia | Consecuencia |
| --- | --- | --- |
| Deck monolítico | `DeckRecord.markdown`, `parseDocument` en `DeckContext.tsx:108` | Todo se carga y procesa al abrir; un deck de 60 secciones pesa y cuesta renderizar |
| Progreso acoplado | `DeckProgress` en `src/lib/storage/progress.ts` | Un solo documento por deck; `sessions` limitado a 100; sin cola entre decks |
| Techo de progreso | `server/Soffia.Api/Program.cs:335` (256 KB) | Riesgo de 413 al acumular tarjetas/quizzes/sesiones en un deck grande |
| Techo de contenido | `server/Soffia.Core/UploadValidation.cs:5` (2 MB markdown, 20 imágenes) | Un deck único multi-materia puede topar |
| Sin edición | Solo `replaceImage` en `DeckContext.tsx`; no hay ruta ni vista de edición | El contenido solo cambia reimportando el `.md` completo |
| Tags planos | `src/lib/tags.ts` (índice plano, filtro OR) | No hay carpetas ni "materia"; no se puede modelar plan de estudios |
| MCP aislado | `mcp/soffia-server.mjs`: solo `get/save` a disco, sin `id` de biblioteca | No puede leer, anexar ni corregir un deck existente |
| MCP sin estado | Cada tool recibe el markdown completo | Reemitir un deck grande en una llamada es caro y frágil (límite de salida) |
| Estilo fijo | `skill/soffia/SKILL.md` | No hay tono/estructura por persona ni por materia |
| Validador por subproceso | `execFile(validator, …)` con `mkdtemp` por llamada | Lento y no alcanza archivos locales |

---

## 2. Arquitectura objetivo

### 2.1 Principios

- **Metadatos e índices en la base; textos largos e imágenes en objetos.** Las consultas que la app necesita a menudo (vence una tarjeta, qué decks hay en esta carpeta, qué sesiones hice) son relacionales y pequeñas. El texto de las secciones no se consulta entero casi nunca: se pide la sección que se va a leer o editar.
- **El deck sigue siendo Markdown portable.** El manifiesto + fragments se pueden ensamblar de nuevo en un único `.md` idéntico al formato actual. Nada de lo aprendido sobre el formato se tira.
- **Escritura por fragmento, con sesión de edición.** El MCP no reemite el deck entero: abre una sesión, escribe/edita los fragmentos afectados, valida y confirma todo junto o nada.
- **Sesiones de primera clase.** Tanto las de estudio (cola SRS multi-deck, reanudable) como las de edición del MCP.
- **El navegador es caché, no dueño.** IndexedDB guarda manifiestos y fragmentos con su hash para lectura offline y arranque rápido; la verdad está en Postgres + R2.

### 2.2 Diagrama de arquitectura objetivo

```mermaid
flowchart TB
  subgraph Cliente["Cliente"]
    WEB["App React + Vite"]
    ED["Editor: CodeMirror 6 + vista previa (render actual)"]
    CACHE[("Caché local: IndexedDB + Cache Storage (por content_hash)")]
    MCPC["Cliente MCP (OpenCode u otro)"]
    WEB --- ED
    WEB --- CACHE
  end

  MCPC -->|"stdio"| MCP["soffia-server.mjs v2"]
  MCP -->|"HTTPS + Bearer token (API token)"| API
  WEB -->|"HTTPS + cookie de sesión"| API

  subgraph Servidor["Servidor (Render Free, .NET 9)"]
    API["API soffia v2"]
    PARSE["Parser/validador + extracción de ítems (.NET, paridad con TS)"]
    DB[("PostgreSQL (Neon): carpetas, decks, manifiesto, ítems, SRS, sesiones, estilo, tokens")]
    OBJ[("Cloudflare R2: chunks .md, imágenes, snapshots")]
    API --> PARSE
    API --> DB
    API --> OBJ
    PARSE --> DB
  end
```

### 2.3 Qué va en cada sitio

| Dato | Dónde | Motivo |
| --- | --- | --- |
| Carpetas, decks, etiquetas, manifiesto de chunks (orden, título, anchor, hash) | Postgres | Consultas y orden baratos |
| Cuerpos Markdown de los chunks (lead + cada H2) | R2 (`decks/{deckId}/chunks/{chunkId}/{hash}.md`) | Texto grande, inmutable por hash, cacheable, versionable |
| Imágenes y portada | R2 (`decks/{deckId}/assets/{key}`) | Ya está así hoy |
| Ítems de estudio derivados (quiz, tarjeta, Q&A) y estado SRS/quiz/qa | Postgres | Cola de repaso y contadores por materia sin leer Markdown |
| Progreso de lectura de secciones | Postgres (`section_reads`) | Por chunk, no por deck entero |
| Sesiones de estudio y eventos | Postgres (`study_sessions`, `study_events`) | Historial, reanudar, métricas por día/alcance |
| Perfiles de estilo y reglas | Postgres (`style_profiles`) | Editables desde la app, inyectables por el MCP |
| Tokens del MCP | Postgres (`api_tokens`, solo hash) | Autenticación de herramientas sin cookie |
| Búsqueda de texto | Postgres FTS (`tsvector` español) | Búsqueda por sección/título sin cargar decks |
| Borradores de edición (tipo pull request) | Postgres (`drafts`, `draft_changes`) | Ediciones del MCP propuestas como borrador; la usuaria acepta o rechaza. Sin historial de versiones |

### 2.4 Tecnologías propuestas

| Capa | Propuesta | Alternativas y compromiso |
| --- | --- | --- |
| Base de datos | **PostgreSQL gestionado en Neon (free)** con EF Core o Dapper desde .NET | *Turso/libSQL*: SQLite vía HTTP, más simple pero otro proveedor y menos potente para FTS/consultas. *Supabase*: Postgres + auth extra que no se necesita; los proyectos free se pausan por inactividad. *D1*: obliga a Workers, incompatible con .NET. |
| API | **Mantener .NET 9 en Render** añadiendo capa de datos y tokens | *Reescribir en Cloudflare Workers + Hono*: unifica plataforma, sin cold starts de Render, pero rehacer la API y sus tests es un proyecto aparte. |
| Objetos | **Mantener Cloudflare R2** con claves direccionadas por hash | Texto de chunks en Postgres haría transacciones más simples pero contradice "no guardarlo todo en la base" y engorda backups/consultas. |
| Frontend | **React + Vite actuales**; añadir TanStack Query (estado de servidor e invalidación) | — |
| Editor | **CodeMirror 6** (`@codemirror/lang-markdown`) a la izquierda + render actual a la derecha | Monaco pesa más y es peor en móvil; un `<textarea>` no da numeración ni resaltado. |
| Búsqueda | Postgres FTS en español + `pg_trgm` opcional para tolerancia a errores | Motor externo (Meilisearch) innecesario para un usuario. |
| Validación/parseo | Portar a .NET el parser de bloques del frontend y extraer ítems de estudio; tests de paridad con fixtures compartidos | Mantener el subproceso Node dentro del contenedor sería más rápido de escribir pero duplica runtime y se rompe con el tiempo. |
| Formato de errores | **Problem Details (RFC 7807)** en todos los endpoints (`Results.Problem`); el front mapea `type/title/status/detail/errors` una sola vez | Mezclar `{ error }` y códigos sueltos obliga a lógica de error distinta en cada pantalla. |
| Auth web | JWT de acceso corto (15 min) en cookie `HttpOnly` + cookie de **refresh** opaca y rotatoria (30 días, hash en `refresh_tokens`) + **CSRF** por doble envío (`soffia_csrf` + header `X-CSRF-Token`) y verificación de `Origin`; reemplaza las credenciales de entorno por la tabla `users` | Access largo sin refresh es más simple pero no revocable; refresh rotatorio con detección de reuso es el estándar |
| Auth MCP | Token personal (`Authorization: Bearer`) emitido desde Ajustes → Tokens de API, guardado como SHA-256 en `api_tokens` con `user_id` | Compartir la cookie no aplica a un proceso stdio; los tokens Bearer no pasan por CSRF. |
| Cifrado | TLS en tránsito; cifrado en reposo gestionado por Neon y R2; **cifrado de aplicación AES-256-GCM** de cuerpos de chunks y assets en R2 con clave por usuario (DEK) envuelta por una KEK en entorno; contraseñas con Argon2id; tokens y refresh tokens solo como hash | Cifrar también columnas de Postgres rompe la búsqueda FTS y el ordenamiento; ver §11.3 |

### 2.5 Dónde se despliega Postgres y qué cubre la capa gratuita

Postgres **no vive dentro de Render**: es un servicio gestionado aparte (Neon) y la API de Render se conecta a él por internet con TLS. La API sigue en Render; la base está en Neon; los objetos en R2.

| Proveedor | Capa gratuita (dic 2026) | ¿Sirve? |
| --- | --- | --- |
| **Neon** (recomendado) | $0 permanente y sin tarjeta; 100 proyectos; **100 CU-horas/mes por proyecto**; **1 GB de almacenamiento** por proyecto (hasta 20 GB total); **5 GB de egress/mes**; escala a cero tras 5 min de inactividad; autoscaling hasta 2 CU; al agotar el mes suspende el cómputo pero **no borra datos**; restore de 6 h; 1 snapshot manual | **Sí.** El plan gratuito es permanente (no es prueba) |
| Render Postgres Free | 1 base por workspace; 1 GB; **expira a los 30 días** (14 de gracia y luego se borra); sin backups ni pooling gestionado | **No** para uso continuo. Si se quiere todo en Render, hay que pasar al plan de pago (desde ~$6/mes) |
| Supabase Free | 500 MB; 2 proyectos; **se pausa tras 1 semana de inactividad** (restaurable hasta 1 año); 5 GB de egress | Posible, pero peor que Neon para uso intermitente |

Por qué Neon encaja con este diseño:

- **La base es pequeña por construcción**: los cuerpos de secciones e imágenes viven en R2; en Postgres solo quedan metadatos, manifiesto, ítems de estudio, SRS, sesiones y perfiles. 1 GB sobra de largo.
- **El scale-to-zero suma, no estorba**: Render Free ya duerme el contenedor por inactividad; Neon suspende el cómputo a los 5 minutos y lo retoma en la siguiente consulta. 100 CU-horas/mes alcanzan para un cómputo de 0,25 CU encendido 400 horas al mes.
- **El egress de Neon no incluye R2**: R2 lo consume la API, no la base; los 5 GB/mes de Neon se gastan solo en ese tráfico pequeño.
- **Conexión**: variable de entorno en Render (p. ej. `SOFFIA_DATABASE_URL`) con la cadena *pooled* de Neon y `sslmode=require`; Npgsql / EF Core desde .NET. Neon está fuera de la red privada de Render, así que va por internet cifrado.
- **Sin render de pago, sin tarjeta**: para el alcance de un solo usuario no hace falta pagar nada.

Alternativas si se quiere un solo proveedor: **Render Postgres de pago** (desde ~$6/mes) o **Cloudflare D1**, pero D1 solo es viable si se migra la API de .NET a Workers.

---

## 3. Modelo de datos

### 3.1 Diagrama entidad-relación

```mermaid
erDiagram
  USERS ||--o{ FOLDERS : "posee"
  USERS ||--o{ DECKS : "posee"
  USERS ||--o{ STYLE_PROFILES : "define"
  USERS ||--o{ API_TOKENS : "emite"
  USERS ||--o{ STUDY_SESSIONS : "realiza"
  USERS ||--o{ STUDY_DAILY : "acumula"
  FOLDERS ||--o{ DECKS : "contiene"
  DECKS ||--o{ DECK_CHUNKS : "se divide en"
  DECKS ||--o{ DECK_ASSETS : "adjunta"
  DECKS ||--o{ DECK_TAGS : "etiquetado"
  TAGS ||--o{ DECK_TAGS : ""
  DECK_CHUNKS ||--o{ STUDY_ITEMS : "produce"
  STUDY_ITEMS ||--o| CARD_STATES : "SRS"
  STUDY_ITEMS ||--o| QUIZ_STATES : "intentos"
  STUDY_ITEMS ||--o| QA_STATES : "reveladas"
  DECKS ||--o{ SECTION_READS : "leida"
  DECK_CHUNKS ||--o{ SECTION_READS : ""
  STUDY_SESSIONS ||--o{ STUDY_EVENTS : "registra"
  STUDY_ITEMS ||--o{ STUDY_EVENTS : ""
  STYLE_PROFILES ||--o{ DECKS : "estilo del deck"
  STYLE_PROFILES ||--o{ FOLDERS : "estilo de carpeta"
  DECKS ||--o{ DRAFTS : "borradores"
  DRAFTS ||--o{ DRAFT_CHANGES : ""
  API_TOKENS {
    uuid id
    uuid user_id
    text token_hash
  }
  DECK_SEARCH {
    uuid chunk_id
    tsvector tsv
  }
```

### 3.2 Tablas principales

> **Multiusuario desde el día uno.** Todas las tablas de dominio llevan `user_id` como dueño. Las claves visibles son únicas **por usuario**, no globales. Ver §3.5.

**`users`** — cuentas del sistema (sin registro público; las crea el owner).

```text
id uuid PK · username text UNIQUE (normalizado, minúsculas)
display_name · password_hash (Argon2id o PasswordHasher) · role 'owner' | 'member'
status 'active' | 'disabled' · is_test bool · token_version int
avatar_key text NULL (objeto en R2, 256–512 px WebP/JPEG) · created_at · last_login_at
```

**`folders`** — organización **plana de un nivel**: cada carpeta es una materia (Cardiología, Pediatría…). Las etiquetas nunca crean carpetas; las carpetas se crean desde la UI.

```text
id uuid PK · user_id FK · name · position int · created_at
UNIQUE (user_id, name)
```

> La carpeta es **solo metadato de UI en Postgres** (`decks.folder_id`). No forma parte de la clave de objeto en R2: mover un deck de carpeta actualiza una columna y no mueve ni renombra objetos. Un deck puede quedar sin carpeta (`folder_id NULL`).

**`decks`** — metadatos y manifiesto lógico; sin cuerpo de texto.

```text
id text PK (slug por usuario) · user_id FK · title · subtitle · description · language · author
cover_key text NULL · folder_id uuid NULL · style_profile_id uuid NULL
summary jsonb · word_count int · created_at · updated_at · last_opened_at
UNIQUE (user_id, id)
```

**`deck_chunks`** — el manifiesto ordenado de fragmentos.

```text
id uuid PK · deck_id FK · kind 'lead' | 'section' | 'subsection' · position int
parent_chunk_id uuid NULL (FK deck_chunks; una 'subsection' apunta a su 'section' raíz)
title · anchor (slug para enlaces internos) · object_key · content_hash
word_count · char_count · updated_at
UNIQUE (deck_id, anchor)
```

**`deck_assets`** — imágenes y portada (en R2):

```text
id uuid PK · deck_id FK · key (ruta relativa) · object_key · content_type · bytes · sha256
```

**`tags` / `deck_tags`** — etiquetas transversales (se conserva el frontmatter `tags`):

```text
tags(id, user_id, key normalizado, label) · deck_tags(deck_id, tag_id)
UNIQUE (user_id, key)
```

**`study_items`** — índice derivado del Markdown al guardar un chunk. Permite la cola de repaso y las métricas sin leer texto.

```text
id uuid PK · deck_id FK · chunk_id FK · kind 'quiz' | 'card' | 'qa'
external_id text NULL (id explícito en el Markdown) · position int
payload jsonb (pregunta/opciones/explicación/frente/reverso) · difficulty int NULL · tags text[]
UNIQUE (deck_id, kind, external_id) WHERE external_id IS NOT NULL
```

**`card_states`** (solo tarjetas, columnas para indexar por vencimiento):

```text
item_id PK/FK · due timestamptz · interval_days int · ease real · reps int
lapses int · last_grade smallint NULL · last_at timestamptz
INDEX (due)
```

**`quiz_states`**: `item_id PK/FK · attempts · correct · last_correct bool · last_at`
**`qa_states`**: `item_id PK/FK · revealed int · last_at`

**`section_reads`**: `deck_id · chunk_id · read_at` (PK `deck_id, chunk_id`)

**`study_sessions`**

```text
id uuid PK · user_id FK · scope_type 'deck' | 'folder' | 'tag' | 'all' · scope_id text NULL
kind 'cards' | 'quiz' | 'qa' | 'mixed' · status 'active' | 'completed' | 'abandoned'
started_at · ended_at NULL · planned_count int · counters jsonb
```

**`study_events`**

```text
id uuid PK · session_id FK · item_id FK NULL · kind · result · grade smallint NULL · at timestamptz
INDEX (session_id, at) · INDEX (item_id, at)
```

**`study_daily`** — agregado diario por usuario para métricas baratas (tipo GitHub). Se actualiza con un upsert por evento; nunca se agrega sobre `study_events` al renderizar.

```text
user_id FK · day date (UTC) · sections_read int · quizzes_attempted int · quizzes_correct int
cards_reviewed int · qa_revealed int · active bool
PK (user_id, day)
```

- **Día**: una fila. **Semana / mes**: `SUM` sobre 7 o ≤31 filas del rango. Sin agregación exploratoria.
- **Métricas del Home**: días estudiados (filas con actividad), secciones leídas, quizzes realizados, éxito medio del día (`quizzes_correct / quizzes_attempted`) — cada una vista en día, semana y mes. Sin año ni proyecciones por ahora.

**`style_profiles`** — el texto que el MCP inyecta como reglas de escritura y formato.

```text
id uuid PK · user_id FK NULL · name · body_md (estilo + reglas)
scope 'global' | 'folder' | 'deck' · folder_id NULL · deck_id NULL
is_default bool · is_shared bool (NULL user_id = perfil compartido que publica el owner) · updated_at
```

> En esta etapa se usa **un solo perfil global por usuario** (`scope = 'global'`, `is_default = true`). Los campos de alcance por carpeta/deck se conservan en el esquema para el futuro, pero la UI y el MCP solo manejan el global.

**`drafts` / `draft_changes`** — edición propuesta sobre el deck vivo, funcionando **como un pull request**: el MCP (o en el futuro la UI) abre un borrador, escribe cambios en staging y lo envía; la usuaria lo **acepta o rechaza** (editarlo desde la UI queda fuera de alcance por ahora).

```text
drafts(id, deck_id, author_user_id, message,
       status 'open' | 'pending' | 'accepted' | 'rejected' | 'discarded',
       base_fingerprint, created_at, submitted_at, resolved_at, resolved_by)
draft_changes(id, draft_id, chunk_id NULL, operation 'create' | 'update' | 'delete' | 'move',
              title, anchor, parent_chunk_id NULL, staged_markdown, staged_position)
```

- **Sin historial de versiones**: no se guardan copias anteriores del deck. O está el deck vigente, o hay borradores pendientes; al aceptar se aplica y el borrador desaparece; al rechazar se descarta.
- **`base_fingerprint`**: hash del manifiesto + metadatos al abrir el borrador. Si el deck cambió mientras el borrador estaba abierto, la aceptación falla con conflicto y el borrador debe descartarse o rehacerse.
- **Aceptar es atómico**: valida el deck ensamblado, escribe objetos nuevos en R2, actualiza manifiesto, ítems y FTS, y elimina el borrador.
- **Borrador visible**: `status = 'pending'` aparece en la app (badge "Borrador pendiente" en el deck) con el diff por chunk para aceptar/rechazar.

**`api_tokens`** — `id · user_id FK · name · token_hash · last_used_at · revoked_at`

**`refresh_tokens`** — `id · user_id FK · family_id · token_hash · expires_at · rotated_at · revoked_at · created_at` (rotación en cada refresh; reuso de un token revocado invalida la familia entera)

**`audit_log`** — `id · actor_user_id FK · target_user_id FK NULL · action · entity · entity_id · at · details jsonb` (acciones del owner sobre otras bibliotecas y cambios sensibles)

**`user_settings`** — `user_id PK/FK · jsonb` (apariencia: tema, resaltado, tamaño, reducir movimiento)

**`deck_search`** — `chunk_id PK · deck_id · tsv tsvector` (contenido `simple`/`spanish`), más búsqueda de decks por título/descripción/tags.

### 3.3 Cómo se corta un deck en fragmentos

Regla de corte: **un fragmento por sección `H2`** (lleva dentro sus `H3` y bloques), más un fragmento `lead` para lo que va entre el `H1` y el primer `H2`. No se corta dentro de un bloque `:::` ni dentro de una sección H2.

```text
deck "fisiologia-renal"
├── frontmatter  → fila en `decks`
├── lead         → chunk 0   (introducción + keypoints de portada)
├── section 01   → chunk 1   "## Anatomía funcional del riñón" (+ sus H3)
├── section 02   → chunk 2   "## Filtración glomerular"
├── …
└── section 54   → chunk 54  "## Casos clínicos"
```

- **IDs estables**: `deck_chunks.id` es un UUID inmutable y `anchor` es el slug (o `{#id}` explícito) para enlaces y anclas. El progreso (`section_reads`) y los ítems se cuelgan del UUID, así que **renombrar o mover una sección conserva su progreso** (hoy se pierde si cambia el slug).
- **Objetos inmutables**: `object_key = users/{userId}/decks/{deckId}/chunks/{chunkId}/{sha256}.md` (imágenes en `users/{userId}/decks/{deckId}/assets/…`). Editar crea un objeto nuevo y actualiza `content_hash`; el objeto anterior queda huérfano y se recolecta al aceptar el borrador (no se conservan versiones).
- **Tamaño**: se apunta a 500–2.500 palabras por sección (lo que ya sugiere la guía de contenido). Si una sección supera ~4.000 palabras, la app avisa como aviso de calidad, no como error.
- **Ensamblado/exportación**: `GET /api/decks/:id/file` concatena frontmatter + lead + chunks en orden → el mismo `.md` de hoy. El archivo por sección también sirve para pedírselo a un agente.
- **Parseo al guardar**: al confirmar un chunk, el API lo parsea (bloques, quizzes, tarjetas, Q&A, imágenes), actualiza `study_items` e índices de búsqueda, y valida. Los ítems guardan `external_id` para mapear el `{#id}` del Markdown con el UUID estable.

### 3.4 Decisión sobre "no guardarlo todo en la base"

Los **cuerpos de texto no viven en Postgres**: solo su hash, longitud y palabras. Lo que sí se **deriva e indexa** en la base son los ítems de estudio (frente/reverso, opciones, explicación), porque son pequeñas piezas estructuradas que el motor de sesiones necesita consultar por vencimiento y alcance. Si se prefiere máxima pureza, esos `payload` también podrían ir a R2 y la base guardar solo metadatos; el coste sería más viajes de red al construir la cola. Recomendación: **payload de ítems en Postgres; markdown de secciones e imágenes en R2.**

### 3.5 Multiusuario, roles y permisos

El soffia actual es estrictamente **de un solo usuario**: las credenciales salen de variables de entorno (`APP_AUTHENTICATION_USERNAME`/`PASSWORD` en `AuthSettings.cs`), la sesión es un JWT firmado guardado en la cookie `soffia_session` (`TokenService.cs`), y en la nube todo comparte un único `index.json` y las mismas claves `decks/{id}/…` (no existe tabla de usuarios ni dueño en ninguna fila). Si no se diseña ahora, añadirlo después obliga a migrar todas las claves y a reasignar datos.

**Modelo recomendado**: bibliotecas privadas por usuario + rol `owner` con acceso global explícito.

| Pieza | Regla |
| --- | --- |
| Dueño de los datos | `user_id` en `folders`, `decks`, `tags`, `style_profiles`, `api_tokens`, `study_sessions` (y por herencia `deck_id` en chunks, ítems, estados, eventos y borradores) |
| Aislamiento | Toda consulta filtra por el usuario autenticado, salvo que su rol sea `owner` |
| Superusuario | `role = 'owner'` puede listar usuarios, crearlos/deshabilitarlos/resetear contraseña y **hacer todo en cualquier biblioteca** (lectura y edición) mediante endpoints admin explícitos (`/api/admin/users/{id}/…`), con registro en `audit_log` (quién, a nombre de quién, qué cambió) |
| Usuaria médica | `role = 'member'`: solo ve y edita su propia biblioteca, su progreso, sus sesiones y sus tokens |
| Usuario de pruebas | `role = 'member'` con `is_test = true`; biblioteca independiente; se puede vaciar/regenerar con un comando sin tocar a los demás |
| Altas | **No hay registro público.** El owner crea/deshabilita usuarios desde una vista "Usuarios" o con un seed CLI; el primer owner se siembra desde entorno en la primera migración |
| Sesión web | Se mantiene la cookie `HttpOnly` (JWT ya existente) añadiendo `sub = user.id` y `role`; `token_version` en `users` permite invalidar todas las sesiones de un usuario (cambio de contraseña, deshabilitado) |
| Tokens MCP | `api_tokens` cuelga de `user_id`; el token hereda el rol y el dueño. El token de la usuaria médica edita su biblioteca; el token del owner puede usar los endpoints admin |
| Perfiles de estilo | Por usuario (`user_id`); el owner puede publicar perfiles **compartidos** (`user_id NULL`, `is_shared`) que quedan como base heredada. Efectivo: deck > carpeta > default del usuario > compartido |
| Claves de objeto | Prefijo `users/{userId}/…` en R2; un deck `id` puede repetirse entre usuarios sin colisión |
| Progreso y sesiones | Siempre por usuario: los `study_sessions` y estados pertenecen a quien estudia; el owner puede verlos pero no se mezclan |
| Defensa extra (opcional) | Row Level Security de Postgres como segunda barrera; no sustituye el filtro de la aplicación y complica el pooling con conexión única, así que es opcional |

Flujo de autorización:

```mermaid
flowchart LR
  REQ["Petición HTTP"] --> AUTH{"¿Cookie de sesión o Bearer token?"}
  AUTH -->|"cookie JWT"| J["Valida firma y token_version"]
  AUTH -->|"Bearer"| T["Hash en api_tokens + revoked_at"]
  J --> U["Resuelve usuario y rol"]
  T --> U
  U --> R{"¿Rol owner?"}
  R -->|"no"| F["Filtra por user_id = usuario"]
  R -->|"sí, operación normal"| F
  R -->|"sí, admin asUser"| A["Acceso a biblioteca de otro usuario + audit_log"]
  F --> H["Handler"]
  A --> H
```

Implicaciones para la migración actual: **todos los datos existentes pertenecen a la usuaria médica** (la pareja), que es la primera cuenta `member` que se crea. El importador toma `target_user` para todo el bundle. El `owner` entra después por los endpoints admin.

---

## 4. Flujos propuestos

### 4.1 Lectura fragmentada

```mermaid
sequenceDiagram
  participant U as Usuaria
  participant A as App React
  participant C as Caché local
  participant API as API v2
  participant O as R2
  U->>A: Abre /deck/:id
  A->>API: GET /api/decks/:id
  API-->>A: metadatos + manifiesto (TOC con chunkId, título, hash) — sin cuerpos
  A->>C: ¿hay chunks cacheados con ese hash?
  loop Secciones visibles o abiertas
    A->>API: GET /api/decks/:id/chunks?ids=... (If-None-Match por hash)
    API->>O: lee objetos de los chunks
    O-->>API: markdown
    API-->>A: cuerpo + ETag
    A->>C: guarda por content_hash
    A->>A: parsea y renderiza solo esas secciones
  end
  U->>A: Responde quiz / valora tarjeta
  A->>API: POST /api/study/sessions/:id/events (o cola offline→sincroniza)
```

**Búsqueda (por deck, en servidor).** La búsqueda **no** dispara la carga de todos los chunks: consulta el índice `deck_search` (FTS en Postgres).

```mermaid
sequenceDiagram
  participant U as Usuaria
  participant A as App React
  participant API as API v2
  participant DB as Postgres (deck_search)
  U->>A: Escribe término en búsqueda del deck
  A->>API: GET /api/decks/:id/search?q=término (debounce)
  API->>DB: FTS sobre chunks de ese deck
  DB-->>API: chunkId, título, fragmento, rank
  API-->>A: resultados (sin cuerpos completos)
  U->>A: Elige un resultado
  A->>API: GET /api/decks/:id/chunks/:chunkId
  A->>A: abre la sección y salta al resaltado
```

- **Sin búsqueda global de contenido.** La biblioteca solo busca por **metadatos** (título, descripción, etiquetas, carpeta), que es una consulta ligera y no toca chunks.
- **Lectura diferida**: los chunks se piden al volverse visibles o al abrir su acordeón (`IntersectionObserver` + prefetch). La búsqueda no depende de tener los chunks en cliente: si el término no está, no se descarga nada; si coincide, se descarga solo el chunk elegido.

### 4.2 Borrador de edición desde el MCP (v2, tipo pull request)

El MCP deja de escribir archivos suelos y pasa a editar la biblioteca real. Cada tanda de trabajo del agente se propone como un **borrador** que la usuaria acepta o rechaza:

```mermaid
sequenceDiagram
  participant M as Modelo
  participant S as soffia-server.mjs v2
  participant API as API v2
  participant DB as Postgres
  participant O as R2
  participant U as Usuaria
  M->>S: soffia_get_format
  S->>API: GET /api/style-profiles/effective?deckId=…
  API-->>S: guía + perfil de estilo + reglas
  S-->>M: formato con sección "Estilo y reglas personalizadas"
  M->>S: soffia_open_draft(deckId, intent)
  S->>API: POST /api/decks/:id/drafts
  API-->>S: draftId, manifiesto actual, base_fingerprint
  loop Por cada sección a tocar
    M->>S: soffia_write_section(draftId, chunkId/anchor, markdown)
    S->>API: PUT /api/drafts/:id/changes (staging)
    API-->>S: validación parcial del chunk
    S-->>M: OK o errores/avisos
  end
  M->>S: soffia_submit_draft(draftId, message)
  S->>API: POST /api/drafts/:id/submit
  API-->>S: borrador pendiente con diff por chunk
  S-->>M: enviado; la usuaria lo aceptará o rechazará
  U->>API: POST /api/drafts/:id/accept (o /reject)
  API->>API: valida deck ensamblado + extrae ítems + FTS
  API->>O: escribe objetos nuevos (hash)
  API->>DB: aplica cambios, borra borrador y objetos viejos
```

- **Antes de enviar nada es visible en la app**: los cambios viven en `draft_changes`.
- **La aceptación es atómica** y escribe primero objetos nuevos (hash) para no dejar referencias colgando.
- **Concurrencia**: si el deck cambió mientras el borrador estaba abierto, `base_fingerprint` no coincide y la aceptación falla con conflicto por chunk en vez de pisar.
- **Sin historial de versiones**: aceptar aplica y descarta el borrador; rechazar lo elimina. No se guardan copias anteriores del deck.
- **Compatibilidad**: `soffia_save_decks` con destino a disco queda como modo "sin API configurada" (ver 4.7).

### 4.3 Inyección de estilo y reglas personalizadas

La usuaria escribe su estilo (tono, nivel de detalle, estructura preferida, tablas, mnemotecnias, nomenclatura médica, cosas que no quiere) en una **sección específica de la app** ("Estilo y reglas").

```mermaid
flowchart LR
  U["Usuaria"] -->|"edita texto en la app"| VIEW["Vista /estilo (perfiles)"]
  VIEW -->|"guarda"| DB[("style_profiles")]
  DB -->|"alcance: deck > carpeta > global"| RES["Perfil efectivo"]
  RES -->|"soffia_get_style (tool)"| MCP["MCP v2"]
  RES -->|"soffia://style (resource)"| MCP
  RES -->|"sección ## Estilo y reglas personalizadas en soffia_get_format"| MCP
  RES -->|"embebido en el prompt crear_deck_soffia"| MCP
  MCP -->|"el modelo lo aplica al escribir cada sección"| OUT["Chunks de deck"]
```

- **Arquitectura del perfil**: `body_md` es texto libre en Markdown, pensado para colarse tal cual en el contexto del modelo. Se puede tener un perfil global por defecto y perfiles por carpeta (ej. Pediatría tiene otro registro) o por deck.
- **Reglas narrativas ahora, verificables después**: el perfil es instrucción para el modelo. Si más adelante se quieren reglas comprobables por máquina (ej. "no usar `:::callout{type=pearl}`", "siempre una tabla comparativa por sección"), se añade un JSON estructurado aparte al perfil y el validador lo hace cumplir. No se mezcla en la primera versión.
- **El MCP nunca depende del repo para el estilo**: se lee de la API; el repo sigue siendo la guía base del formato.

### 4.4 Sesiones de estudio reales

Hoy cada modo de estudio es una vista por deck y las "sesiones" son solo un contador dentro del progreso del deck. Propuesta:

```mermaid
flowchart TB
  U["Usuaria abre un deck"] --> SEL["Estudiar deck: tarjetas / quiz / Q&A"]
  SEL -->|"GET /api/study/due?deckId=…"| SRV["API: vencidas + nuevas del deck"]
  SRV --> Q["Cola de sesión"]
  Q -->|"POST /api/study/sessions"| S[("study_sessions (active) por deck")]
  S --> RUN["Sesión en curso: tarjetas / quiz / Q&A"]
  RUN -->|"cada respuesta"| EV["POST events → study_events + actualiza estado SRS/quiz/qa"]
  RUN -->|"pausa / cierre"| S
  S -->|"reabrir (estado del deck)"| RUN
  RUN -->|"fin"| DONE["completed + historial del deck"]
```

- **Alcance por deck (hoy)**: el estado de estudio es del deck — **sesión activa reanudable** + **historial de todas sus sesiones**. El esquema admite alcance por carpeta/etiqueta/todo para el futuro, pero la UI no expone un "Estudiar global" en esta etapa.
- **Estudio persistido en el deck**: el dashboard del deck muestra su sesión actual (si existe) y su histórico; las estadísticas generales son contadores mínimos en el Home, no consultas exploratorias.
- **Cola en el servidor**: la app pide la cola (ítems con su payload), no descarga los decks. El `payload` del ítem alcanza para mostrar frente/reverso, quiz y Q&A sin leer Markdown.
- **Reanudable**: si se cierra el móvil a mitad, la sesión queda `active` y se retoma por donde iba (índice de avance en `counters`).
- **Historial real**: `study_events` alimenta el historial por deck y los contadores mínimos del Home; sustituye el array de 100 sesiones embebido.
- **Offline**: la app encola eventos en IndexedDB y los sube al volver la red; SRS se actualiza de forma idempotente por `event id`.

### 4.5 Edición directa en la app

Nueva ruta `/deck/:id/edit`:

```mermaid
flowchart LR
  subgraph UI["Vista de edición (v1: una columna)"]
    SIDE["Panel de propiedades: título, subtítulo, descripción, tags, carpeta, portada, idioma"]
    TREE["Índice de secciones (manifiesto): reordenar, crear, borrar"]
    EDIT["Editor Markdown del chunk actual (fuente)"]
    PREV["Vista previa renderizada (opcional / diferida junto con split view)"]
    SIDE --- TREE
    EDIT -.->|"mejora posterior"| PREV
  end
  EDIT -->|"guardar chunk (debounce / Ctrl+S)"| API["PUT /api/decks/:id/chunks/:chunkId (If-Match revisión)"]
  SIDE --> API2["PATCH /api/decks/:id"]
  API --> VAL["validación + actualización de ítems y búsqueda"]
```

- **Split view (opcional / diferida)**: la vista dividida izquierda Markdown ↔ derecha renderizado queda como mejora posterior; no bloquea ninguna fase. La primera versión del editor es de una columna: Markdown fuente del chunk + panel de propiedades, con guardado por sección y validación al guardar. Cuando se añada, en móvil será un conmutador Editar/Vista.
- **Propiedades sin frontmatter a mano**: título, descripción, tags, carpeta, idioma, portada y perfil de estilo se editan como formulario; el frontmatter se regenera al exportar. El frontmatter dentro del editor se muestra en solo lectura para no desincronizar la base.
- **Guardado por sección**: nunca se reescribe el deck completo desde la UI; se guarda el chunk editado y se recalcula su parte del índice.
- **Estilo Markdown**: el render actual ya usa `markdown-it` con reglas propias (tablas redimensionables, callouts). "Estilo GitHub" se acota a tokens de tema/tipografía y reglas de tablas, no a reemplazar el renderer; se expone como opción de apariencia si se quiere (ver sección 6).

### 4.6 Organización: carpetas planas + etiquetas

- **Carpetas planas de un nivel**: cada carpeta representa una materia. Se crean en la UI (o por MCP) y los decks se asignan o mueven entre carpetas desde la UI; el R2 no se toca al mover.
- **Etiquetas** se conservan tal cual (frontmatter `tags`) para lo transversal: `examen`, `repaso`, `difícil`, `parcial-2`. **No** crean carpetas.
- **Filtros excluyentes**: se filtra **por carpeta o por etiquetas**, no ambos a la vez; si hubiera las dos activas, **la carpeta manda** (se limpia el filtro de etiquetas). Las etiquetas mantienen la lógica OR actual dentro de su filtro.
- **Biblioteca**: lista simple de carpetas (con "Sin carpeta" si hay decks sueltos) + filtro de etiquetas + búsqueda por metadatos.
- **MCP**: `soffia_list_folders`, `soffia_create_folder`, `soffia_move_deck`, `soffia_set_properties` para administrar todo esto sin tocar archivos.

### 4.7 Flujo de migración de datos actuales

```mermaid
flowchart TB
  subgraph Origen
    L["App actual local: IndexedDB soffia (decks, assets, progress)"]
    N["App actual nube: R2 (markdown, assets, index.json, progress/*.json)"]
  end
  L -->|"botón Migrar a v2 (mismo origen) lee IndexedDB"| BUN["Bundle de migración (JSON + archivos)"]
  N -->|"script lee R2/API actual"| BUN
  BUN -->|"POST /api/migrate/legacy"| MIG["Importador v2"]
  MIG -->|"1 deck → 1 row + lead + chunks H2"| DB[("Postgres")]
  MIG -->|"assets → R2; chunks → R2"| OBJ[("R2")]
  MIG -->|"progreso y sesiones (mapa de IDs)"| DB
  MIG -->|"informe de validación y conflictos"| REP["Reporte de migración"]
```

Pasos y correspondencia:

| Actual | Nuevo |
| --- | --- |
| `DeckRecord.markdown` | fila `decks` + chunks `lead` y por cada `H2` |
| `DeckRecord.assets` / `assetUrls` | `deck_assets` + objetos en R2 |
| `DeckRecord.tags` | `tags` + `deck_tags` |
| `DeckRecord.summary` | `decks.summary` (recalculado, no se confía en el viejo) |
| `DeckProgress.sections[slug]` | `section_reads` vía `anchor → chunk_id` |
| `DeckProgress.quizzes[id]` | `quiz_states` vía `external_id` |
| `DeckProgress.cards[id]` | `card_states` (due/interval/ease/reps/lapses tal cual) |
| `DeckProgress.qa[id]` | `qa_states` |
| `DeckProgress.sessions[]` | `study_sessions` + eventos agrupados por `at` y tipo |
| Ajustes `localStorage` | `user_settings` (una fila JSON) |

Reglas de migración:

1. **No se toca el origen.** La app vieja sigue viva durante la transición; el bundle se puede regenerar.
2. **Idempotente por deck**: reimportar el mismo `id` actualiza el deck existente en v2 sin duplicar (se empareja por `decks.id` y por hash de chunk).
3. **Mapa de progreso**: los IDs de elementos (quiz/tarjeta) se buscan primero por `external_id` explícito y, si no, por el hash actual del parser; lo que no sepa mapear se reporta y se guarda en progreso huérfano recuperable, nunca se descarta en silencio.
4. **Verificación**: tras importar, el motor de v2 ensambla el `.md` de cada deck y lo compara con el original (hash) antes de marcar la migración como correcta.

### 4.8 MCP v2: catálogo de herramientas

| Grupo | Herramienta | Qué hace |
| --- | --- | --- |
| Contexto | `soffia_get_format` | Guía base + `## Estilo y reglas personalizadas` del perfil efectivo |
| Contexto | `soffia_get_schema` | Esquema JSON actualizado (carpetas, propiedades, estilo) |
| Contexto | `soffia_get_style` | Perfil global de redacción/reglas del usuario (se aplica siempre) |
| Contexto | `soffia_get_example` | Ejemplos (se añade uno de deck grande por secciones) |
| Lectura | `soffia_list_folders` / `soffia_list_decks` | Árbol de carpetas y biblioteca filtrable |
| Lectura | `soffia_get_deck` | Metadatos + manifiesto (TOC) + estadísticas, sin cuerpos |
| Lectura | `soffia_get_section` | Markdown de un fragmento (`chunkId` o `anchor`) |
| Lectura | `soffia_search` | Búsqueda full-text **dentro de un deck** (`deckId` obligatorio) |
| Edición | `soffia_open_draft` | Abre un borrador sobre un deck y devuelve el manifiesto y `base_fingerprint` |
| Edición | `soffia_write_section` | Crea/reemplaza el markdown de una sección dentro del borrador |
| Edición | `soffia_delete_section` / `soffia_move_section` | Borra o reordena dentro del borrador |
| Edición | `soffia_set_properties` | Edita título, descripción, tags, carpeta, idioma, perfil de estilo |
| Edición | `soffia_submit_draft` / `soffia_discard_draft` | Valida y envía el borrador para aceptar/rechazar, o lo descarta |
| Edición | `soffia_create_deck` / `soffia_move_deck` / `soffia_create_folder` | Alta de decks y organización |
| Validación | `soffia_validate_section` / `soffia_validate_deck` | Valida un borrador o el deck ensamblado |

- **Transporte**: el servidor MCP sigue siendo stdio local, pero cada herramienta llama a la API v2 con `SOFFIA_API_URL` y `SOFFIA_API_TOKEN`.
- **Sin token configurado**: el servidor arranca en **modo archivos** (comportamiento actual: `soffia_save_decks` a disco) y lo anuncia en las instrucciones, para no romper a quien no usa la nube.
- **Recursos**: se añaden `soffia://style` y `soffia://format` sigue; el prompt `crear_deck_soffia` pasa a pedir `soffia_open_draft` + `soffia_submit_draft` en lugar de `soffia_save_decks`.
- **Una responsabilidad por tool**: se separa "escribir contenido" de "cambiar propiedades" y de "organizar".

---

## 5. API v2 (esbozo)

| Método y ruta | Uso |
| --- | --- |
| `GET /api/decks?folder=&tag=` | Biblioteca filtrada |
| `POST /api/decks` · `PATCH /api/decks/:id` · `DELETE /api/decks/:id` | Alta, propiedades (incluida `folder_id`), baja |
| `GET /api/decks/:id` | Metadatos + manifiesto (TOC, hashes) |
| `GET /api/decks/:id/chunks?ids=` | Cuerpos de fragmentos con `ETag` (batch) |
| `PUT /api/decks/:id/chunks/:chunkId` (`If-Match`) | Guardar fragmento desde el editor |
| `POST /api/decks/:id/chunks` · `DELETE …/chunks/:chunkId` · `POST …/chunks/reorder` | Añadir, borrar, reordenar secciones |
| `GET /api/decks/:id/file` | Exportar `.md` ensamblado |
| `GET /api/decks/:id/search?q=` | Búsqueda FTS **dentro del deck** (chunks de ese deck) |
| `GET /api/decks?q=` | Búsqueda de biblioteca por **metadatos** (título, descripción, tags, carpeta) |
| `GET /api/folders` · `POST/PATCH/DELETE /api/folders/:id` | Árbol de carpetas |
| `GET /api/study/due?deckId=…` · `POST /api/study/sessions` | Cola y apertura de sesión (por deck) |
| `GET /api/study/sessions/:id` · `POST …/events` · `POST …/finish` | Estado, respuestas, cierre |
| `GET /api/decks/:id/study-state` | Estado de estudio del deck: sesión activa + historial de sesiones del deck |
| `GET/PATCH /api/style-profile` | Perfil global de redacción del usuario (uno por usuario) |
| `GET /api/me` · `PATCH /api/me` · `POST /api/me/password` · `PUT /api/me/avatar` | Perfil, credenciales y avatar |
| `GET /api/me/stats` | Métricas generales mínimas del home (contadores simples) |
| `POST /api/decks/:id/drafts` · `GET /api/decks/:id/drafts` · `GET /api/drafts/:id` | Abrir/listar borradores y ver su diff |
| `PUT /api/drafts/:id/changes` · `POST /api/drafts/:id/submit` · `POST /api/drafts/:id/accept` · `POST /api/drafts/:id/reject` · `DELETE /api/drafts/:id` | Editar borrador, enviarlo, aceptarlo, rechazarlo o descartarlo |
| `GET/POST/DELETE /api/tokens` | Tokens del MCP |
| `POST /api/migrate/legacy` | Importar bundle de la app actual |
| `GET/POST/PATCH /api/users` (owner) | Administración de usuarios (crear, deshabilitar, reset) |

---

## 6. Features nuevas en la app (resumen)

> Decisiones de UI y alcance confirmadas en la ronda de diseño: ver **§9**.

1. **Shell shadcn + sidebar izquierda**: Inicio, Mis decks, MCP (tabs Estilo de redacción | Conexión y tokens), Perfil (Cuenta + Apariencia) y Usuarios (solo owner). Menú del avatar abajo con Perfil y Cerrar sesión.
2. **Inicio**: saludo "Hola, {nombre}", banner fijo de marca (no personalizable), últimos decks visitados, métricas generales mínimas y CTA **Nuevo deck**.
3. **Biblioteca con carpetas**: árbol lateral dentro de Mis decks, filtro de etiquetas, búsqueda por metadatos, mover decks, alta/renombrado de carpetas.
4. **Nuevo deck**: diálogo con importar archivo/carpeta, pegar Markdown, desde URL, crear vacío y copiar prompt para el MCP.
5. **Editor por sección** (`/deck/:id/edit`): edición del Markdown del chunk actual en una columna, índice para añadir/reordenar/borrar secciones, validación al guardar. La **vista dividida** (fuente ↔ render en vivo) es opcional y diferida.
6. **Panel de propiedades**: título, subtítulo, descripción, tags, carpeta, idioma, autor y portada sin tocar YAML.
7. **Estilo de redacción** (dentro de MCP): un único perfil **global** por usuario, siempre inyectado al agente; vista previa del texto que recibe el MCP.
8. **Sesiones de estudio por deck**: estado de estudio del deck = sesión activa reanudable + historial de todas sus sesiones; quiz, tarjetas y Q&A por deck. Sin "Estudiar" global.
9. **Métricas tipo GitHub en el Home**: días estudiados, secciones leídas, quizzes realizados y éxito medio (día, semana y mes), servidas desde `study_daily`; sin año ni proyecciones en esta etapa.
10. **Perfil y apariencia**: nombre visible, contraseña, avatar (imagen comprimida a ~256–512 px WebP/JPEG de calidad media con recorte), tema, color de resaltado, tamaño de texto y reducir movimiento.
11. **Tokens MCP**: crear/revocar desde la pestaña Conexión del MCP, con el snippet de configuración del cliente.
12. **Usuarios (owner)**: crear, deshabilitar, resetear contraseña y, si se decide, cambiar de biblioteca.
13. **Descarga/exportación**: exportar deck ensamblado `.md` y exportar carpeta completa.
14. **Errores consistentes**: el API responde **Problem Details (RFC 7807)** y la UI los muestra con un formato único (toast/inline).
15. **Enlaces persistentes**: `/formato` y `/llms.txt` siguen públicos, enlazados discretamente (footer del Home o pestaña MCP).

---

## 7. Plan de migración por fases

| Fase | Alcance | Entregables | Riesgo principal |
| --- | --- | --- | --- |
| **F0 · Cierre de decisiones** | Sin decisiones de diseño abiertas; revisión final del documento y arranque de F1 | Este documento + ADR corto | Consistencia del alcance |
| **F1 · Datos y API núcleo** | Monolito hexagonal por módulos (§11.2) + esquema Postgres con `users`/roles y `user_id` en todas las tablas, endpoints de decks/carpetas/chunks/estilo/tokens/usuarios/avatar, objetos en R2 cifrados (§11.3), **JWT corto + refresh rotatorio + CSRF**, auth Bearer para MCP, login por tabla `users`, **Problem Details** en todos los errores, chunker por código (§12) | API v2 desplegada junto a la v1; tests .NET + API + arquitectura | Paridad del parser .NET con TS; no dejar sin filtro de `user_id` ningún endpoint |
| **F2 · Shell shadcn + lector fragmentado + migración** | Estructura de componentes (§11.1: ui + common + features), Tailwind + shadcn, sidebar y rutas (Inicio, Mis decks, MCP, Perfil, Usuarios), cliente API con caché (IndexedDB/Cache Storage), lector que carga manifiesto y chunks (incluidos subchunks continuos) con búsqueda por deck en servidor, importador `POST /api/migrate/legacy`, botón "Migrar a v2" en la app actual | Usuaria puede leer su biblioteca migrada en v2 y comparar; Home con saludo, recientes y métricas tipo GitHub | Mapa de progreso e ítems huérfanos |
| **F3 · Editor básico, propiedades y organización** | Editor de una columna por chunk + panel de propiedades, carpetas planas de un nivel con filtros excluyentes, perfil global de redacción, perfil/apariencia/avatar, tokens MCP en UI. Split view CodeMirror queda **opcional y fuera de la ruta crítica** | Alta/edición de contenido y organización desde la app sin reimportar | Conflictos de edición (revisión por `If-Match`) |
| **F4 · Sesiones de estudio y SRS en base** | Extracción de ítems al guardar, `card_states`/`quiz_states`/`qa_states`, sesiones por deck con sesión activa reanudable e historial, eventos, contadores mínimos para Inicio, cola offline | Estado de estudio persistido por deck | Doble fuente de verdad si conviven v1 y v2 |
| **F5 · MCP v2** | Tools de lectura/edición, búsqueda por deck, sesiones de edición, inyección del estilo global, modo archivos de respaldo, tests MCP | `soffia-server.mjs` v2 + guía actualizada + `/llms.txt` | Que el agente no abuse de borrar/reescribir (mitigado por sesión y revisión) |
| **F6 · Retirada** | Dejar de leer IndexedDB como fuente, retirar endpoints v1 y `index.json` de R2, limpiar docs y tests | Repo y nube solo v2 | Pérdida de datos si F2/F4 no se verificaron; por eso migración idempotente + comparación de hash |

Criterio de paso entre fases: los tests existentes (`npm test`, `npm run typecheck`, `dotnet test`, `npm run test:api`, `npm run test:mcp`) siguen en verde, y cada fase añade sus pruebas de contrato.

---

## 8. Compatibilidad

- **Formato Markdown intacto**: el usuario sigue teniendo archivos `.md` exportables e importables en la app vieja y en la nueva; los bloques `:::` no cambian.
- **Skill y `/llms.txt`**: se actualizan con las reglas nuevas (secciones, estilo, edición por chunk). La guía portable puede seguir sirviendo a clientes sin MCP.
- **Sin modo local**: el proyecto queda como **nube privada** con caché en el navegador para lectura offline; no se mantiene un modo "sin backend" ni el build estático/single-file como destino soportado.

---

## 9. Decisiones confirmadas (ronda de UI y alcance)

| Tema | Decisión |
| --- | --- |
| Base de datos | **Neon Postgres** (plan gratuito permanente; Render Free Postgres descartado por expirar a 30 días). Render + Neon + R2 + Pages |
| Modo local | **No existe modo local**: todo es web (nube privada + caché en el navegador). El build estático/single-file no es un modo soportado; queda solo como posible artefacto de respaldo |
| Navegación | Sidebar izquierda: Inicio · Mis decks · MCP · Perfil · Usuarios (solo owner). Avatar abajo con Perfil y Cerrar sesión |
| Inicio | Saludo "Hola, {nombre}" en español, **banner fijo de marca** (no personalizable), últimos decks visitados, métricas tipo GitHub (días estudiados, secciones leídas, quizzes realizados, éxito medio) en día/semana/mes, CTA Nuevo deck |
| Estudiar | **Sin pestaña global**. El estudio se persiste por deck: sesión activa reanudable + historial de todas las sesiones del deck. Si hay stats, solo contadores generales no exploratorios |
| Búsqueda | **Por deck y en servidor** (FTS sobre `deck_search`); nunca obliga a cargar todos los chunks. Biblioteca: búsqueda solo por metadatos |
| Carga de contenido | Diferida por visibilidad/acordeón, con caché por hash; la búsqueda no depende de que los chunks estén en cliente |
| Crear/agregar deck | CTA principal en Inicio y Mis decks → diálogo con archivo/carpeta, pegar, URL, vacío y prompt MCP; drag & drop en Mis decks |
| Organización | **Carpetas planas de un nivel** (materia) creadas en la UI; etiquetas no crean carpetas; mover deck entre carpetas = cambiar `folder_id` (R2 intacto) |
| Filtros | Carpeta y etiquetas son **excluyentes**; la carpeta tiene prioridad. Etiquetas conservan lógica OR actual |
| Datos migrados | Todos los datos actuales pertenecen a **la usuaria médica** (primera cuenta `member`); el owner entra por admin |
| Owner | Puede **hacer todo** en cualquier biblioteca, con endpoints admin y `audit_log` |
| Usuario de pruebas | **No por ahora**: solo `owner` y la cuenta `member` de la usuaria médica. La vista Usuarios queda para crear cuentas cuando haga falta |
| Métricas | Tipo GitHub: días estudiados, secciones leídas, quizzes realizados, éxito medio; granularidad **día / semana / mes** (sin año ni proyecciones) |
| Chunking | Lo decide **código del servidor**, nunca el modelo: la IA sube el documento o la sección H2 y el algoritmo la parte (ver §12) |
| Arquitectura app | Frontend de componentes compuestos (shadcn + `common` + features), backend hexagonal modular (ver §11) |
| Seguridad | Datos de usuario cifrados en tránsito y reposo + cifrado de aplicación en R2; JWT corto + refresh rotatorio + CSRF (ver §11.3) |
| Ediciones del MCP | **Borradores tipo pull request** (`drafts` + `draft_changes`): la usuaria acepta o rechaza; **sin historial de versiones** del deck. Editar un borrador desde la UI queda fuera de alcance por ahora |
| Reglas de redacción | **Un solo perfil global por usuario** (por ahora), siempre inyectado; texto narrativo para el modelo. Sin reglas verificables por validador en esta etapa |
| MCP y estilo | Fusionados en una pestaña **MCP** con tabs **Estilo de redacción** y **Conexión y tokens** |
| Editor | Edición por sección en una columna + panel de propiedades. **Vista dividida (CodeMirror ↔ render) opcional y diferida**; no bloquea |
| Perfil | Cuenta (nombre, contraseña, avatar con recorte y compresión a WebP/JPEG ~256–512 px, calidad media) + Apariencia (tema, resaltado, tamaño, reducir movimiento) |
| Cerrar sesión | En el menú del avatar, abajo de la sidebar |
| Owner / permisos | Simple: `owner` y `member`; vista Usuarios solo para owner; sin ACL complejas. `owner` puede operar sobre otras bibliotecas con contexto admin explícito |
| Idioma | Español en toda la UI |
| shadcn | Base de componentes para el chrome (no cubre bloques de estudio/render, que siguen custom). Requiere Tailwind + variables CSS con los tokens actuales |
| React | Suficiente: se mantiene React 19 + Vite + TanStack Query. Lo especializado son librerías puntuales (CodeMirror si/donde se necesite, virtualización si hiciera falta), no cambiar de framework |
| Errores | API con **Problem Details (RFC 7807)** uniforme; frontend con mapeo único de errores |
| Estados y validaciones | Skeletons, vacíos por contexto, confirmaciones, toasts y banner de admin: a criterio del diseño con componentes shadcn |

## 10. Decisiones abiertas

**No quedan decisiones de diseño abiertas.** Todo lo anterior quedó cerrado en §9: sin modo local, carpetas planas de un nivel, filtros excluyentes con prioridad de carpeta, datos migrados a nombre de la usuaria médica, owner con control total, métricas diarias/semanales/mensuales, usuario de pruebas descartado, chunking automático por código (§12), seguridad (§11.3) y ediciones del MCP como borradores aceptables/rechazables (sin versiones). Listo para arrancar F1.

---

## 11. Arquitectura de la aplicación

### 11.1 Frontend: componentes que lo embeben todo

Principios:

- **`components/ui`** = primitivas shadcn sin lógica de negocio (Button, Dialog, Sheet, Tabs, DropdownMenu, Table, Input, Avatar, Skeleton, Toast/Sonner…).
- **`components/common`** = componentes **compuestos** que embeben datos, estado y comportamiento: `PageHeader`, `EmptyState`, `ErrorState`, `SkeletonBlock`, `DataTable`, `ConfirmDialog`, `FormField`, `StatCard`, `AvatarCropper`, `MarkdownEditor`, `MarkdownPreview`, `SectionTree`, `TagFilter`. Se usan tal cual; una página compone 1–3 de estos y **no crea variantes ad hoc**.
- **`features/*`** = únicos autorizados a conocer la API y el estado de su dominio. Exportan componentes de página; su estado de servidor va en TanStack Query con `queryOptions` por feature (DRY de claves y fetchers).
- **DRY**: si algo se repite dos veces, sube a `common` (si es UI), `lib` (si es lógica) o `hooks` (si es comportamiento). No se duplican primitivas de shadcn ni se reescriben wrappers por página.
- **Estilos**: solo Tailwind + tokens en variables CSS (`data-theme`, `data-accent`, `data-font-scale`, `reduceMotion`); `cn()` para variantes; cero CSS por componente.
- **Un componente por archivo**, props tipadas, y los estados loading/empty/error/permiso se resuelven **dentro** del componente compuesto, no en la página.

```text
src/
├── app/
│   ├── router.tsx
│   ├── providers.tsx            (QueryClient, Auth, Theme, Toast)
│   └── layouts/                 (AppShell, AuthLayout)
├── components/
│   ├── ui/                      (shadcn: button, dialog, sheet, tabs, table, ...)
│   └── common/                  (compuestos con todo embebido)
│       ├── PageHeader
│       ├── EmptyState / ErrorState / SkeletonBlock
│       ├── DataTable / ConfirmDialog / FormField
│       ├── StatCard / TagFilter / AvatarCropper
│       └── SectionTree / MarkdownEditor / MarkdownPreview
├── features/
│   ├── auth/                    (login, sesión, refresh)
│   ├── home/                    (saludo, banner, recientes, métricas)
│   ├── library/                 (Mis decks, carpetas, filtros, nuevo deck)
│   ├── reader/                  (lector por chunks, TOC, búsqueda en deck)
│   ├── editor/                  (edición por sección, propiedades)
│   ├── study/                   (dashboard del deck, quiz, tarjetas, Q&A, historial)
│   ├── mcp/                     (estilo de redacción global, tokens y conexión)
│   ├── profile/                 (cuenta, contraseña, avatar, apariencia)
│   └── users/                   (solo owner)
├── lib/                         (api client, errores ProblemDetails, query keys, caché, parser/render, cn)
├── hooks/                       (useDebounce, useMediaQuery, ...)
├── styles/                      (tailwind.css, tokens)
└── test/                        (setup, fixtures, helpers)
```

### 11.2 Backend: hexagonal por módulos (monolito modular)

Cada módulo tiene **Domain → Application → Infrastructure** y expone endpoints en su capa de presentación. `shared` contiene **solo** lo repetido de verdad.

```text
server/
├── Soffia.Api/                          # composition root: DI, middleware, ProblemDetails, mapeo de endpoints
├── Soffia.Modules.Shared/
│   ├── Domain/                          (UserId, Result, DomainError, value objects, entidades base)
│   ├── Application/                     (IClock, ICurrentUser, IUnitOfWork, IObjectStore, paginación)
│   └── Infrastructure/                  (accesos Postgres base, R2, crypto/cifrado, JWT/refresh, CSRF)
├── Soffia.Modules.Identity/
│   ├── Domain/                          (User, Role, RefreshToken, ApiToken, AuditEntry)
│   ├── Application/                     (Login, Refresh, Logout, usuarios, tokens, admin)
│   └── Infrastructure/                  (repos, hashing, JWT, endpoints /api/auth /api/users /api/tokens)
├── Soffia.Modules.Profile/
│   ├── Domain/                          (Preferencias/apariencia, avatar)
│   ├── Application/                     (perfil, contraseña, avatar, settings)
│   └── Infrastructure/                  (repos, almacenamiento de avatar, endpoints /api/me)
├── Soffia.Modules.Decks/
│   ├── Domain/                          (Deck, Chunk, ChunkingPolicy ← chunker puro, Draft, DraftChange)
│   ├── Application/                     (usecases de decks, chunks, editor, búsqueda, import/export, migración)
│   └── Infrastructure/                  (repos, parser .NET, R2, FTS, endpoints /api/decks)
├── Soffia.Modules.Library/
│   ├── Domain/                          (Folder, Tag)
│   ├── Application/                     (organización: carpetas, etiquetas, mover deck, filtros)
│   └── Infrastructure/                  (repos, endpoints /api/folders /api/tags)
├── Soffia.Modules.Study/
│   ├── Domain/                          (StudySession, StudyEvent, SrsState, DailyStats)
│   ├── Application/                     (cola, sesión activa, registro de eventos, métricas dia/semana/mes)
│   └── Infrastructure/                  (repos, endpoints /api/study, upsert study_daily)
├── Soffia.Modules.Agent/
│   ├── Domain/                          (StyleRules)
│   ├── Application/                     (leer/actualizar perfil global de redacción, perfil efectivo)
│   └── Infrastructure/                  (repos, endpoints /api/style-profile)
└── tests/
    ├── *Tests.Unit/                     (por módulo: dominio puro, chunker, SRS, chunking policy)
    ├── *Tests.Integration/              (API + Postgres de pruebas)
    └── *Tests.Architecture/             (NetArchTest: Domain no referencia Infrastructure, módulos no se pisan infra, etc.)
```

Reglas:

- **Domain** no referencia nada de infraestructura (ni EF, ni HTTP, ni R2). **Application** define puertos (interfaces) y orquesta casos de uso. **Infrastructure** implementa adaptadores (repositorios, R2, SMTP no aplica, endpoints).
- **Entre módulos** solo se habla por contratos de `Application` (interfaces públicas), nunca por infraestructura ni toqueteando tablas ajenas. Un módulo por esquema en Postgres (`identity.*`, `decks.*`, `study.*`).
- **Migraciones** por módulo, dueñas de su esquema. **Tests de arquitectura** en CI para que la dirección de dependencias no se degrade.
- `shared` solo entra cuando hay dos usos reales; si algo solo lo usa un módulo, vive en ese módulo.

### 11.3 Seguridad: cifrado, JWT + refresh y CSRF

**Cifrado**

- **Tránsito**: TLS/HSTS en todas las capas; el API habla con Neon y R2 por conexión cifrada.
- **Reposo (infraestructura)**: Neon y R2 cifran en reposo (AES-256 gestionado) → cubre "todo dato en reposo" a nivel plataforma.
- **Aplicación (R2)**: cuerpos de chunks, imágenes y avatares se cifran con **AES-256-GCM** antes de subirlos, con una **DEK por usuario** envuelta por una **KEK** que vive solo en variables de entorno del API (envelope encryption). Si alguien lee el bucket, solo ve ciphertext.
- **Secretos**: contraseñas con **Argon2id** (o PasswordHasher); `api_tokens` y `refresh_tokens` se guardan solo como hash SHA-256; nada de tokens ni contenido en logs.
- **Límite del cifrado de aplicación en Postgres**: si se cifraran las columnas de texto de Postgres, dejarían de funcionar la búsqueda FTS y el orden. Por eso: Postgres queda con cifrado en reposo de Neon y `deck_search` conserva el índice derivado; si se requiere que ni el operador de la base vea contenido, habría que mover la búsqueda a cliente o eliminar FTS. Recomendación: cifrado de aplicación en R2 + cifrado gestionado en Neon.

**Sesión con JWT + refresh + CSRF**

```mermaid
sequenceDiagram
  participant B as Navegador
  participant API as API v2
  participant DB as Postgres
  B->>API: POST /api/auth/login (user, password)
  API->>DB: verifica Argon2id
  API-->>B: Set-Cookie: access JWT (15 min, HttpOnly) + refresh (30 d, HttpOnly, Path=/api/auth/refresh) + csrf (legible)
  B->>API: POST /api/auth/refresh (cookies + X-CSRF-Token)
  API->>DB: valida refresh hash, no revocado; rota (revoca el viejo, crea nuevo en la familia)
  API-->>B: nuevo access JWT + nuevo refresh + csrf
  B->>API: petición normal (cookie access + X-CSRF-Token en mutaciones)
  API->>API: valida JWT, Origin y CSRF
  Note over B,DB: Reuso de un refresh ya rotado → revoca toda la familia y exige login
```

- **Access JWT** (15 min): claims `sub`, `role`, `token_version`; cookie `HttpOnly; Secure; SameSite=Lax`.
- **Refresh token**: opaco (256 bits), cookie `HttpOnly` restringida a `/api/auth/refresh`, rotatorio; tabla `refresh_tokens` con `family_id`, `expires_at`, `revoked_at`. Reuso ⇒ revoca la familia.
- **CSRF**: doble envío — cookie `soffia_csrf` (no HttpOnly) y header `X-CSRF-Token` obligatorio en mutaciones; `SameSite=Lax` + verificación de `Origin` como segunda capa. El endpoint de refresh también exige CSRF.
- **Logout / cambio de contraseña / usuario deshabilitado**: revoca refresh tokens y sube `token_version` (invalida access JWT vigentes).
- **MCP**: tokens Bearer opacos, sin cookie ni CSRF; heredan `user_id` y `role`.

---

## 12. Política de chunking automático (código, no IA)

La IA **no decide cortes**: sube el documento completo o una sección `H2` (por defecto) y el **chunker del servidor** (función pura y determinista dentro de `Decks.Domain/ChunkingPolicy`) hace el reparto. La UI nunca muestra las costuras: los chunks de una misma sección se renderizan seguidos.

```mermaid
flowchart TD
  IN["Entrada: documento o sección H2 (markdown)"] --> P["Parser canónico: H1/H2/H3 reales y bloques ::: / fences"]
  P --> LEAD["Lo anterior al primer H2 → chunk lead"]
  P --> SEC["Por cada H2: contar palabras"]
  SEC --> C1{"¿≤ maxWords?"}
  C1 -->|"sí"| ONE["1 chunk section (H2 y todo su contenido)"]
  C1 -->|"no"| H3{"¿tiene H3 fuera de bloques/code fences?"}
  H3 -->|"no"| NOSPLIT["1 chunk section + aviso de validación (no se puede dividir)"]
  H3 -->|"sí"| SPLIT["Chunk 1 = H2 + contenido antes del primer H3 + primer H3<br/>Resto: un chunk subsection por cada H3 siguiente<br/>parent_chunk_id → sección raíz"]
```

Reglas del algoritmo:

- **Corte primario**: por `H2` (secciones). **Corte secundario** solo si una sección supera `maxWords` (configurable, propuesta `SOFFIA_CHUNK_MAX_WORDS=1500`): se parte por `H3`.
- **El primer `H3` va dentro del primer chunk** de la sección junto con el `H2` y su contenido previo (como pediste); los `H3` restantes son chunks `subsection` hijos.
- **Nunca se corta** dentro de un bloque `:::` (quiz, flashcards, steps, callout, grid…), de un bloque de código ni de una tabla; los `###` dentro de `:::steps`, `:::flashcards` o code fences **no** son límites de corte (el parser los reconoce como contenido del bloque).
- Una sección sin `H3` que supere `maxWords` se queda en un solo chunk y el validador avisa ("sección larga sin H3 para dividir").
- Si un `H3` solitario supera `maxWords`, no se subdivide: queda un chunk y se avisa.
- **Salida determinista**: misma entrada ⇒ mismos chunks; IDs de chunk estables por `deckId + anchor`; `content_hash` por chunk.
- **UI continua**: el manifiesto agrupa `subsection` bajo su `section`; el lector muestra un solo `H2` seguido de todos sus subchunks en orden (carga perezosa por visibilidad, sin marcas visibles). La búsqueda devuelve el chunk que coincide y el lector salta a esa parte de la sección.
- **Pruebas**: casos de unidad del chunker con ejemplos (sin H3, con N H3, con `:::flashcards` y `###`, fences, sección gigante, idioma con acentos) y test de contrato con el parser TS.
