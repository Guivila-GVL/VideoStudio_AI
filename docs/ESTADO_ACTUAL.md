# Estado Actual — Proyecto Videos

> Actualizado automáticamente: 04/12/2026 19:10 | Categoría: **Producción Audiovisual**

## 1. Descripción Resumida y Alcance (Dossier Detallado y Contenido Vivo)

**Lema / Definición corta:** Generación de Vídeos Cortos Narrativos a partir de Libros y Capítulos Literarios

### 1.1 Propósito, Visión y Objetivo del Proyecto

**Estudio de producción integral para crear vídeos cortos verticales (TikTok, Instagram Reels y YouTube Shorts) con Human-in-the-Loop y consistencia visual.**

Este proyecto nació para reemplazar los flujos complejos y frágiles basados en bots de Telegram y webhooks de n8n por una **aplicación web visual, potente y local** (al estilo de *Proyecto Comentarista*).

Permite convertir cualquier texto, capítulo de libro, microrrelato o idea en un vídeo vertical de alto impacto (1080×1920) con:

Haz doble clic en el archivo:

Esto abrirá automáticamente tu navegador en `http://localhost:8001`.

**Especificaciones y puntos clave del proyecto:**
- Consistencia de Personajes: Inyección de rasgos físicos fijos del protagonista en cada escena.
- Aprobación Human-in-the-Loop vía Telegram: Envío automático de propuestas visuales de personajes y escenarios por Telegram con botones (Aprobar, Rechazar, Rehacer) y reconocimiento de respuestas en lenguaje natural («sí», «no», «no cuadra»).
- Desglose Storyboard: Guion adaptado al ritmo de retención de redes sociales (gancho, nudo y desenlace).
- Locución Neuronal: Integración con ElevenLabs (voces de estudio como George, Charlie, Sarah) y gTTS (gratuito sin API Key).
- Imágenes Verticales (9:16): Generación con FLUX (alta definición, ultrarrápido y sin coste) o DALL-E 3, con soporte para subir imágenes propias.
- Renderizado FFmpeg: Animación con movimiento dinámico Ken Burns (zoom y paneo suaves) y subtítulos quemados de alto contraste.
- Previsualizador de Smartphone: Simulador interactivo de TikTok / Reels para comprobar el vídeo antes de descargarlo.

### 1.2 Diagnóstico Ejecutivo: Qué Tenemos Ahora vs. Siguiente Paso

- **¿Qué tenemos consolidado hoy?:** Proyecto Videos cuenta actualmente con **15 de 16 tareas completadas (94%)**, integrando en disco 19 módulos/archivos de código, 77 endpoints API, 7 etapas documentadas en el flujo de proceso, 4 suites de test (8 pruebas), con punto de acceso operativo en `http://localhost:8001`. La última modificación consolidada es **#217 «Implementar definitivamente #102 10114514/consistency-reference-prompt en 2. Consistencia visual de personajes y escenarios (#P3)»** (Skill #102 integrada en Paso 2: helpers en consistency_reference_skill.py, regla de preservación de sombras nocturnas en craft_environment_prompt y enrich_scene_prompt_with_anchors, hoja 6 vistas opt-in (formato_vista=seis_vistas) en...)
- **¿Cuál debería ser el siguiente paso inmediato?:** **Mejorar síntesis y análisis de títulos en botón «Crear con IA»** [Tarea #328 · En curso] (Mejora del título de cada tarea  Aquí el trabajo sería que, cuando escribimos una nueva tarea y la ayudamos a crear con la IA, es muy importante el título que pongamos, porque va a ser...). Es la única acción abierta actualmente para dejar el bloque cerrado al 100%.

### 1.3 Arquitectura, Stack y Piezas Conectadas

- **Stack tecnológico detectado:** Python + FastAPI · Uvicorn ASGI · FFmpeg Audio/Vídeo · TTS Neuronal (ElevenLabs / OpenAI / gTTS) · n8n Workflows
- **Servicio / URL principal:** http://localhost:8001 (Puerto `8001`)
- **Ubicación local:** `D:\OneDrive\04_Desarrollo_proyectos\2026_Proyecto_Videos`
- **Cobertura del protocolo ecosistema:** ✅ README.md · ✅ PROCESO_PROYECTO.md · ✅ ARQUITECTURA_PROCESO.md · ✅ REGISTRO_HITOS.md · ✅ GitHub · ✅ OneNote · ✅ NotebookLM

### 1.4 Todo lo que Contiene Hoy el Proyecto (Inventario Vivo del Repositorio)

**Módulos, servicios y lógica principal:**
- `app/main.py`
- `app/core/coherence_auditor.py` — Define: encode_image_to_base64, audit_character_sheet, audit_scenery_background, audit_and_heal_characters
- `app/core/consistency_reference_skill.py`
- `app/core/document_parser.py` — Define: extract_pages_and_text, extract_text_from_bytes, detect_chapters, parse_document
- `app/core/draft_25d_engine.py`
- `app/core/image_engine.py`
- `app/core/project_manager.py` — Define: slugify, get_project_folder, format_file_size, list_all_projects
- `app/core/script_generator.py`
- `app/core/telegram_approvals.py` — Define: get_n8n_webhook_config, trigger_n8n_clip_approval_webhook, get_telegram_config, send_telegram_api
- `app/core/telegram_generic_wizard.py`
- `app/core/tts_engine.py`
- `app/core/video_gen_engine.py`
- `app/core/video_renderer.py`
- `n8n/scripts_db/scratch_agent_insert.py` — Define: generate_random_id
- `n8n/scripts_db/scratch_agent_langchain_insert.py` — Define: generate_random_id
- `n8n/scripts_db/scratch_insert.py` — Define: generate_random_id
- `n8n/scripts_db/scratch_openai_insert.py` — Define: generate_random_id
- `n8n/scripts_db/scratch_update_telegram.py`
- ... y 1 módulos/archivos de código adicionales en el repositorio.

**APIs, endpoints y automatización:**
- **API FastAPI (77 endpoints):** `GET /`, `GET /api/status`, `GET /api/voices`, `GET /api/projects`, `GET /api/projects/{project_id}`, `DELETE /api/projects/{project_id}`, `GET /api/projects/{project_id}/documents/content`, `POST /api/projects`, `POST /api/projects/{project_id}/analyze-book`, `GET /api/projects/{project_id}/narrator`, `POST /api/projects/{project_id}/narrator/save`, `POST /api/projects/{project_id}/narrator/test-voice` (+65 rutas adicionales)
- **Flujos de automatización n8n (16):** `n8n/scripts_db/credenciales_backup/cred.json`, `n8n/scripts_db/credenciales_backup/cred_elevenlabs.json`, `n8n/scripts_db/credenciales_backup/cred_header_fix.json`, `n8n/scripts_db/credenciales_backup/cred_telegram.json`, `n8n/workflows/flujo_aprobacion_clips_telegram.json`, `n8n/workflows/flujo_fase1_agente.json`, `n8n/workflows/flujo_fase1_langchain.json`, `n8n/workflows/flujo_fase1_openai.json`
- **Scripts de arranque y operación:** `iniciar_videos.bat`

**Interfaz de usuario, vistas y entregables:**
- `app/static/css/style.css`
- `app/static/js/app.js`
- `app/templates/index.html`

**Documentación estructural y fases:**
- **Documentos estratégicos y de arquitectura (6):** `docs/ARQUITECTURA_PROCESO.md`, `docs/ESTRATEGIA_CONSISTENCIA_VISUAL.md`, `docs/ESTRATEGIA_VOCES_NARRACION.md`, `docs/PROCESO_PROYECTO.md`, `docs/REGISTRO_HITOS.md`, `docs/plan_proyecto.md`

**Validación técnica y pruebas automatizadas:**
- `tests/test_api.py` (1 pruebas)
- `tests/test_app.py` (1 pruebas)
- `tests/test_consistency_skill102.py` (5 pruebas)
- `tests/test_telegram_approvals.py` (1 pruebas)

### 1.5 Mapa Funcional Paso a Paso (`docs/PROCESO_PROYECTO.md`)

1. **Ingesta de libro/capítulo y guion Storyboard**
   - *Qué hace:* Transforma un capítulo literario o idea en un guion vertical con gancho, nudo y desenlace optimizado para retención.
   - *Archivos clave:* `app/core/, docs/plan_proyecto.md`
   - *Skills aplicadas:* `04_NotebookLM_Antigravity`
2. **Consistencia visual de personajes y escenarios**
   - *Qué hace:* Define rasgos físicos fijos del protagonista y escenarios para mantener coherencia en todas las escenas del vídeo.
   - *Archivos clave:* `proyectos/banco_consistencia_global.json, docs/ESTRATEGIA_CONSISTENCIA_VISUAL.md, app/core/consistency_reference_skill.py, app/core/project_manager.py, app/core/script_generator.py, tests/test_consistency_skill102.py`
   - *Skills aplicadas:* `#102 10114514/consistency-reference-prompt` (adoptada definitivamente, prueba A/B P3 validada: hoja de 6 vistas sin bordes opt-in con formato_vista=seis_vistas, perfiles de 9 atributos, fichas de props multi-estado y regla de preservación de sombras en escenas nocturnas aplicada automáticamente en craft_environment_prompt y enrich_scene_prompt_with_anchors; evidencias en validacion/pruebas_skills/P3)`
3. **Aprobación Human-in-the-Loop vía Telegram**
   - *Qué hace:* Envía propuestas visuales por Telegram con botones (Aprobar/Rechazar/Rehacer) y procesa respuestas en lenguaje natural.
   - *Archivos clave:* `proyectos/telegram_wizard_state.json, n8n/workflows/`
   - *Skills aplicadas:* `02_n8n_Antigravity`
4. **Generación de imágenes verticales (9:16)**
   - *Qué hace:* Genera escenas en formato vertical con FLUX, Pollinations o DALL-E 3 a partir de los prompts aprobados.
   - *Archivos clave:* `app/main.py, scratch/`
5. **Locución neuronal y narración de audio**
   - *Qué hace:* Genera en producción la pista de voz narrada con Edge Neural, ElevenLabs o gTTS aplicando por defecto las 3 mejoras adoptadas de wind-comic (`services/tts.service.ts`): 1) modulación emocional por frase (velocidad y tono dinámicos), 2) voz diferenciada para narrador y personajes en diálogos, y 3) timestamps exactos por frase (`.sentences.json`) y por palabra (`.words.json`) para subtítulos sincronizados.
   - *Archivos clave:* `app/core/tts_engine.py, app/main.py, docs/ESTRATEGIA_VOCES_NARRACION.md, validacion/pruebas_skills/P1/`
   - *Skills aplicadas:* `#87 ChrisChen667788/wind-comic (patrón services/tts.service.ts)`
6. **Ensamblado y renderizado FFmpeg (Ken Burns + Subtítulos)**
   - *Qué hace:* Une imágenes, audio, efecto Ken Burns (zoom/paneo) y subtítulos quemados en un MP4 final 1080x1920.
   - *Archivos clave:* `scripts/ensamblar_video.py`
7. **Previsualización móvil y cierre de hitos**
   - *Qué hace:* Revisión en simulador TikTok/Reels, exportación y registro del hito del proyecto.
   - *Archivos clave:* `app/templates/, docs/REGISTRO_HITOS.md`
   - *Skills aplicadas:* `03_Gestion_Proyecto`

### 1.6 Evolución Incorporada con las Últimas Modificaciones

- **#217 Implementar definitivamente #102 10114514/consistency-reference-prompt en 2. Consistencia visual de personajes y escenarios (#P3)** (2026-11-27): Skill #102 integrada en Paso 2: helpers en consistency_reference_skill.py, regla de preservación de sombras nocturnas en craft_environment_prompt y enrich_scene_prompt_with_anchors, hoja 6 vistas opt-in (formato_vista=seis_vistas) en...
- **#212 Probar / Adaptar Skill #102 10114514/consistency-reference-prompt en 2. Consistencia visual de personajes y escenarios (#P3)** (2026-11-27): Evaluada y adaptada de forma aislada la Skill #102 (10114514/consistency-reference-prompt) en Paso 2 (Consistencia visual de personajes y escenarios) mediante app/core/consistency_reference_skill.py sin sustituir producción. Adaptadas...
- **#211 Implementar definitivamente #87 ChrisChen667788/wind-comic (patrón services/tts.service.ts) en Paso 5: Locución neuronal y narración de audio (#P1)** (2026-11-27): Implementada definitivamente en producción la Skill #87 ChrisChen667788/wind-comic (patrón services/tts.service.ts) en el Paso 5 (Locución neuronal y narración de audio): 1) synthesize_speech en app/core/tts_engine.py ejecuta por...
- **#208 Probar / Adaptar Skill #87 ChrisChen667788/wind-comic (patrón services/tts.service.ts) en Paso 5: Locución neuronal y narración de audio (#P1)** (2026-11-27): Adaptado el patrón services/tts.service.ts de Skill #87 (ChrisChen667788/wind-comic) en Paso 5 (app/core/tts_engine.py) sin alterar synthesize_speech en producción. Añadidas las 3 mejoras: 1) modulación emocional por frase...
- **#102 ¿Puedes abrirme igual otro análisis en OneNote para ver cómo podemos** (2026-11-11): Analisis exhaustivo, resolucion e integracion de voces en espanol nativo completados. Diagnostico raiz: OpenAI y ElevenLabs imponian fonetica anglosajona foranea y la libreria comunitaria de ElevenLabs esta bloqueada en cuentas...
- **#101 Pónmelo en una hoja de OneNote: estrategia para mejorar** (2026-11-11): Elaborada y documentada la estrategia integral para resolver la incoherencia visual y de personajes en Platero y yo y la producción de libros ilustrados. Se analizó la causa raíz del fallo en el Capítulo 1 (uso de Text-to-Image...
- **#23 Alineación de Flujo Telegram para Aprobaciones Humanas** (2026-11-11): Integración completa del webhook n8n y flujo de Telegram para envío y aprobación de clips pre-ensamblado. Activado webhook n8n videostudio-scene-approval con botones Aprobar y Regenerar escena. Validación exitosa de los 15 tests...
- **#24 Banco de Consistencia de Personajes (--cref / LoRA)** (2026-11-11): Implementado y verificado el Banco de Consistencia de Personajes (--cref / LoRA): 1) Creadas y catalogadas las 13 hojas de referencia (1080x1920, 4 vistas en cuadricula 2x2) en los 3 proyectos (platero_y_yo, el_principito,...

## 2. Estado Actual

- **Progreso global:** 94% (15/16 tareas completadas)
- **En curso / lanzadas:** 1
- **Pendientes en backlog:** 0
- **Servicio activo:** http://localhost:8001

**Últimos hitos completados:**
- **#217 Implementar definitivamente #102 10114514/consistency-reference-prompt en 2. Consistencia visual de personajes y escenarios (#P3)** — Skill #102 integrada en Paso 2: helpers en consistency_reference_skill.py, regla de preservación de sombras nocturnas en craft_environment_prompt y enrich_scene_prompt_with_anchors, hoja 6 vistas opt-in (formato_vista=seis_vistas) en...
- **#212 Probar / Adaptar Skill #102 10114514/consistency-reference-prompt en 2. Consistencia visual de personajes y escenarios (#P3)** — Evaluada y adaptada de forma aislada la Skill #102 (10114514/consistency-reference-prompt) en Paso 2 (Consistencia visual de personajes y escenarios) mediante app/core/consistency_reference_skill.py sin sustituir producción. Adaptadas...
- **#211 Implementar definitivamente #87 ChrisChen667788/wind-comic (patrón services/tts.service.ts) en Paso 5: Locución neuronal y narración de audio (#P1)** — Implementada definitivamente en producción la Skill #87 ChrisChen667788/wind-comic (patrón services/tts.service.ts) en el Paso 5 (Locución neuronal y narración de audio): 1) synthesize_speech en app/core/tts_engine.py ejecuta por...
- **#208 Probar / Adaptar Skill #87 ChrisChen667788/wind-comic (patrón services/tts.service.ts) en Paso 5: Locución neuronal y narración de audio (#P1)** — Adaptado el patrón services/tts.service.ts de Skill #87 (ChrisChen667788/wind-comic) en Paso 5 (app/core/tts_engine.py) sin alterar synthesize_speech en producción. Añadidas las 3 mejoras: 1) modulación emocional por frase...
- **#102 ¿Puedes abrirme igual otro análisis en OneNote para ver cómo podemos** — Analisis exhaustivo, resolucion e integracion de voces en espanol nativo completados. Diagnostico raiz: OpenAI y ElevenLabs imponian fonetica anglosajona foranea y la libreria comunitaria de ElevenLabs esta bloqueada en cuentas...

**Últimos cambios en Git:**
- `bc31981` chore(#217): retirar endpoint/test redundantes de skill102 (la integracion canonica vive en craft_* y enrich_scene_prompt_with_anchors) (2026-11-27)
- `bee44e5` feat(hito): Implementar definitivamente #102 10114514/consistency-reference-prompt en 2. Consistencia visual de personajes y escenarios (#P3) [protocolo-completado] (2026-11-27)
- `04e378b` feat(hito): Probar / Adaptar Skill #102 10114514/consistency-reference-prompt en 2. Consistencia visual de personajes y escenarios (#P3) [protocolo-completado] (2026-11-27)
- `e350e33` feat(hito): Implementar definitivamente #87 ChrisChen667788/wind-comic (patrón services/tts.service.ts) en Paso 5: Locución neuronal y narración de audio (#P1) [protocolo-completado] (2026-11-27)
- `23f181e` feat(draft-25d): motor 2.5D de marionetas canon a 0,00 EUR con acciones fisicas multicapa y correccion de orden de prompts (2026-11-19)
- `3f6f963` feat(workflow): 2-phase Draft(0€)/Final(Pro) pipeline, rich narrative & video action scripting, and complete Chapter 2 draft (2026-11-19)

## 3. Siguientes Propuestas de Mejora

1. [Tarea #328 · En curso] **Mejorar síntesis y análisis de títulos en botón «Crear con IA»** — Mejora del título de cada tarea  Aquí el trabajo sería que, cuando escribimos una nueva tarea y la ayudamos a crear con la IA, es muy importante el título que pongamos, porque va a ser...

## 4. Referencias Rápidas

- GitHub: https://github.com/Guivila-GVL/VideoStudio_AI
- OneNote: https://onedrive.live.com/redir.aspx?cid=DEB33F3AA7A42A08&page=edit&resid=DEB33F3AA7A42A08!51019&parId=DEB33F3AA7A42A08!sf02d26e36fc644b083ecc5cc01178893&wd=target%28Desarrollo%20Proyectos%2FVideoStudio%20AI.one%7C8e021b72-4558-4e6e-939d-f243563a3b99%2F02.%20Listado%20de%20Actividades%7Ce8e8959d-7918-4b75-b4fd-0ebbe9ca7ebc%2F%29
- NotebookLM: https://notebook.google.com/notebook/9b94c2f0-bd34-46d0-9d54-18eb57d3ff95
