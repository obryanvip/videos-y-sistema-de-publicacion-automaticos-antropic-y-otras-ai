# videos-y-sistema-de-publicacion-automaticos-antropic-y-otras-ai
https://gemini.google.com/app/84427570bda62156
genera el cideo dando le la informacion videos largos con videos inscrustados, si no logra subirlo crea el zip con todos lo necesario descripcion y todo como en la tercera imagen v4
<img width="1440" height="900" alt="image" src="https://github.com/user-attachments/assets/a66026f8-249e-47cb-9d23-85c44978f012" />
<img width="1440" height="900" alt="image" src="https://github.com/user-attachments/assets/92e4432f-8f87-40b5-a0fe-a1a437b14235" />
<img width="1440" height="900" alt="image" src="https://github.com/user-attachments/assets/14662acb-6fc5-496b-95aa-94ffa798927f" />

Aquí tienes los dos prompts listos para copiar y pegar cuando quieras pedirle a una IA (o a tu propio flujo) que cree o regenere ambos programas desde cero:

Prompt 1: Versión Stock / IA Realista (2D / Video Documental y Shorts)
Crea un workflow completo de GitHub Actions (.github/workflows/youtube-autopublish.yml) en Python 3.12 que automatice la creación y publicación de videos en YouTube (16:9 horizontal y 9:16 Shorts) de forma gratuita usando únicamente recursos gratuitos o APIs gratuitas:

Investigación en vivo y cero duplicados: Conéctate a la API de YouTube Data v3 para leer los últimos 15 títulos del canal y evitar repetir temas; recopila noticias y datos verificables en tiempo real mediante Google News RSS y la API de Wikipedia.

Guion, SEO y verificación: Usa google-genai (gemini-4-hydrogen) con salida JSON estructurada para generar título SEO (<= 68 caracteres), descripción con capítulos y fuentes reales, 15–20 etiquetas, comentario inicial, prompt de miniatura y escenas con narración natural. Audita el JSON con NVIDIA NIM (nvidia/llama-3.3-nemotron-super-49b-v1.5 con respaldo en nvidia/llama-3.1-nemotron-ultra-253b-v1 y nvidia/nemotron-3-nano-30b-a3b).

Voz, visuales 2D/Stock y subtítulos: Genera la narración por escena con edge-tts (con respaldo de gemini-3.8-flash-tts) extrayendo marcas de tiempo para crear subtítulos .ass y .srt. Descarga clips de video en Pixabay Videos (sin repetir IDs) o, como respaldo, genera imágenes con Cloudflare Workers AI (@cf/black-forest-labs/flux-1-schnell) o Pixabay Photos aplicándoles movimiento Ken Burns (zoompan) con FFmpeg (-preset veryfast -crf 23), cama musical ambiental sutil y normalización de audio a -14 LUFS.

Miniatura, metadatos y publicación resiliente: Genera una miniatura 1280x720 (< 2 MB) con Pillow, guarda metadata.json y youtube_seo.txt antes de subir, refresca el token OAuth de YouTube justo antes de transferir y sube el video en bloques de 16 MB con num_retries=5 y manejo de BrokenPipeError / ConnectionResetError con 3 reintentos automáticos, subiendo también la miniatura, el archivo .srt y el comentario inicial, además de guardar todo como artefacto de GitHub Actions.

Prompt 2: Versión Animación 3D Diorama (Estilo Núcleo Tech / TekIAndo con Blender)
Crea un workflow completo de GitHub Actions (.github/workflows/youtube-autopublish-3d.yml) que genere y publique automáticamente YouTube Shorts (9:16) y videos (16:9) con animación 3D estilo diorama divulgativo (como Núcleo Tech / TekIAndo) 100% gratis en ubuntu-latest:

Entorno y motor 3D: Instala blender, ffmpeg y fuentes tipográficas en Ubuntu, y genera un script de Python para Blender (blender -b --factory-startup -P ...) usando el motor rápido EEVEE (BLENDER_EEVEE_NEXT / BLENDER_EEVEE) sin necesidad de GPU.

Escenario, personaje y carteles 3D: Construye un estudio 3D con fondo azul degradado, suelo reflejante, iluminación de 3 puntos y cámara con desplazamiento suave. Modela un personaje minimalista con traje, gafas, brazos articulados y boca animada sincronizada con el habla, junto con un cartel inferior 3D con marco dorado que muestre el título corto de cada escena (<= 20 caracteres). Incluye 4 composiciones 3D dinámicas según la escena (dual_vs con anillo neón y dos chips, motherboard_socket, comparison_bars con 4 barras animadas ascendentes y stacked_chiplets apilados en 3D).

Guion, voz y subtítulos karaoke superiores: Usa Google News RSS + Wikipedia + gemini-4-hydrogen (auditado con NVIDIA Nemotron) para estructurar 6–7 escenas ágiles con hook inicial y pregunta final, asignando a cada escena su scene_type, banner_text y color de acento. Sintetiza la voz con edge-tts (WordBoundary) y genera subtítulos .ass posicionados en el tercio superior (Alignment=8) que iluminen en blanco brillante cada palabra pronunciada sobre el resto del texto en gris suave, más archivo .srt para SEO.

Ensamblaje, respaldo y subida a YouTube: Mezcla voz y música ambiental suave a -14 LUFS con FFmpeg (-preset veryfast -crf 23), genera miniatura 1280x720, guarda metadata.json y youtube_seo.txt antes de publicar, refresca credenciales OAuth y sube a YouTube con num_retries=5 y reintentos automáticos ante BrokenPipeError / ConnectionResetError, adjuntando todo como artefacto de Actions.

Si en algún momento quieres combinarlos en un solo archivo con selector desplegable (blender_3d vs stock), el archivo youtube-autopublish-3d.yml que generamos justo arriba ya incluye ambos modos en el menú visual_style al ejecutar el workflow manualmente.
