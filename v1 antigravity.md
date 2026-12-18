ya tengo estos CLOUDFLARE_ACCOUNT_ID
4 days ago
CLOUDFLARE_API_TOKEN
4 days ago
GEMINI_API_KEY
last week
NVIDIA_API_KEY
last week
PIXABAY_API_KEY
last week
YT_CLIENT_ID
last week
YT_CLIENT_SECRET
last week
YT_REFRESH_TOKEN ahora necesito automatizar publicacion de youtube profeionalmente y gratis optimizado con seo y contenido de calidad, contenido actractivo y bien confirmado,  videos profesionales en todos los ambitos y de excelente calidad en un solo archivo para githubaction yml

He creado el flujo completo en un único archivo de GitHub Actions listo para copiar a tu repositorio en .github/workflows/youtube-autopublish.yml:


  
Archivo generado: youtube-autopublish.yml

  
Te recomiendo abrir o configurar C:/Users/USER/.gemini/antigravity/scratch/youtube-automation como tu espacio de trabajo activo si deseas versionarlo directamente desde allí.

  
Cómo aprovecha tus 8 secretos (100% gratis y con respaldos automáticos)

  

  

YT_CLIENT_ID, YT_CLIENT_SECRET, YT_REFRESH_TOKEN


  

  
Lee los últimos 15 títulos publicados en tu canal (fetch_recent_channel_titles) para no repetir temas.

  
Publica el video en 1080p (16:9) o Shorts (9:16), aplica miniatura personalizada (1280×720 JPEG), sube los subtítulos .srt para indexación SEO en YouTube y publica un primer comentario de interacción. Si algún scope opcional (captions o commentThreads) no está habilitado en tu token, registra un aviso y continúa sin fallar la subida.

  

  

  

  

GEMINI_API_KEY (google-genai + gemini-4-hydrogen)


  

  
Consulta primero noticias reales recientes (Google News RSS) y hechos enciclopédicos (Wikipedia REST API) para anclar el guion en fuentes reales.

  
Intenta usar google_search grounding nativo de Gemini (si tu cuenta tiene grounding habilitado) y, si está en capa gratuita estricta, usa automáticamente las fuentes en vivo recopiladas.

  
Produce un plan JSON estructurado con gancho inicial en los primeros 3 segundos, narración natural por escenas, capítulos, etiquetas SEO, título <= 68 caracteres y fuentes verificadas.

  
Opcionalmente soporta gemini-3.8-flash-tts si seleccionas tts_engine: gemini, con respaldo automático a edge-tts.

  

  

  

  

NVIDIA_API_KEY (NVIDIA NIM: meta/llama-3.3-70b-instruct / qwen/qwen2.5-72b-instruct)


  

  
Ejecuta una segunda pasada independiente de fact-checking y edición SEO contra las fuentes reales recopiladas para corregir cifras o afirmaciones dudosas y mejorar el CTR del título.

  
Funciona también como generador de respaldo completo si GEMINI_API_KEY alcanza algún límite temporal.

  

  

  

  

PIXABAY_API_KEY


  

  
Descarga clips de video HD/4K distintos para cada escena (used_video_ids evita repetir clips), con respaldo a fotografías de Pixabay animadas con zoom cinematográfico Ken Burns.

  

  

  

  

CLOUDFLARE_ACCOUNT_ID y CLOUDFLARE_API_TOKEN


  

  
Usa Workers AI (@cf/black-forest-labs/flux-1-schnell) para generar el fondo cinematográfico sin texto de la miniatura (que luego Pillow maqueta en 1280×720 con degradado, insignia y titular de alto contraste) e ilustraciones de respaldo cuando Pixabay no tiene video para una escena.

  

  

  
Calidad audiovisual integrada en el .yml

  
Audio profesional: voz neuronal (edge-tts por defecto, gratis e ilimitado con timestamps palabra por palabra, o gemini-3.8-flash-tts), compresor + filtro paso alto, cama musical ambiental armónica opcional (-28 dB generada con FFmpeg libre de copyright) y masterización a -14 LUFS (loudnorm=I=-14:TP=-1.5:LRA=11).

  
Video y subtítulos: H.264 High Profile a 30 fps con corrección de color unificada, viñeta sutil, rótulos animados de capítulo y subtítulos quemados .ass sincronizados escena por escena, más .srt adjunto para YouTube.

  
Validación realizada: comprobada la indentación YAML (0 errores) y la sintaxis Python del script embebido mediante ast.parse (1196 líneas de Python válidas). Nota: la ejecución completa contra las APIs externas y FFmpeg se realizará directamente en tu runner ubuntu-latest de GitHub Actions.

  
Cómo probarlo de forma segura la primera vez

  
Copia youtube-autopublish.yml a .github/workflows/youtube-autopublish.yml en tu repositorio de GitHub.

  
En Actions → YouTube Pro Auto-Publisher → Run workflow, ejecuta primero con dry_run: true (generará final_youtube_video.mp4, thumbnail.jpg, subtitles.srt y metadata.json como artefacto descargable sin subir nada) o con privacy_status: unlisted.

  
Una vez conforme, déjalo correr automáticamente según el cron (0 15 * * 1,3,5: lunes, miércoles y viernes a las 15:00 UTC) o lánzalo manualmente cuando quieras.
