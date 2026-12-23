# Preferencias de los feeds

Este archivo dice qué entra en cada feed. La tarea de cada mañana lo lee antes de actualizar los feeds. Puedes editarlo cuando quieras.

## noticias.xml — Noticias

- Blog oficial de Claude: los artículos de su RSS, https://claude.com/blog/rss.xml. Título traducido al español con prefijo "[Claude]". No se buscan noticias de IA en otras webs: solo los blogs oficiales de esta lista.
- Blog oficial de OpenAI: los artículos de su RSS, https://openai.com/news/rss.xml (incluye anuncios, investigación y casos de clientes). Título traducido al español con prefijo "[OpenAI]".
- Formato de cada artículo: resumen completo en español (unas 200-400 palabras) que quite lo irrelevante (presentaciones, relleno, enlaces a otros posts, citas promocionales largas) pero deje lo importante: qué es, cómo funciona, datos y cifras, para quién está disponible y limitaciones. Organizado con subtítulos y listas cuando ayude.
- Imágenes: la portada del post arriba y las imágenes y vídeos del artículo en su sitio (máximo 4), con un pie de foto en español. Sin logotipos ni iconos. Al final, enlace al artículo original.
- Noticias marcadas como importantes: si sale una noticia de que los "inicios de sesión guardados" (saved logins) de Claude llegan a España, a Europa o fuera de EE. UU., el título empieza por "⭐ IMPORTANTE" y arriba del resumen va un aviso destacado. Además del blog, para esto se mira el changelog oficial (https://claude.com/changelog/rss.xml), pero del changelog solo se añade esa noticia, no las demás.
- HCP Arquitectos (estudio de arquitectura de Málaga, hcparquitectos.com): las noticias que publique el propio estudio. Fuente: su RSS en español, https://hcparquitectos.com/es/feed/. Título con prefijo "[HCP]". Como publican poco, sus noticias se quedan 30 días en vez de 7. Si un día no hay nada nuevo, no se añade nada.

## videos-claude.xml — Vídeos de Claude

- Vídeos del canal de YouTube de Claude (https://www.youtube.com/@claude, canal UCV03SRZXJEz-hchIAogeJOg) que duren menos de 15 minutos. Sin Shorts.
- Añadir los vídeos nuevos que salgan; mantener como mucho los 20 más recientes.
- Cada vídeo lleva el reproductor incrustado, la miniatura, un resumen de 1-2 frases en español y la duración.

## ocio.xml — Ocio

- (por definir)

## Reglas

- Resúmenes en español escritos con palabras propias y con enlace a la fuente (en noticias.xml, con el formato completo de arriba).
- Mantener las noticias de los últimos 7 días; quitar las más antiguas (excepto las de HCP, que se quedan 30 días).
- No repetir la misma noticia aunque la cuenten varios medios.
- Marcar los rumores como rumores.
