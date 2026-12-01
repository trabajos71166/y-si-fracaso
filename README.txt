¿Y SI FRACASO? — SITIO WEB PARA PUBLICAR

ESTRUCTURA
index.html
recursos/introduccion.mp3
recursos/oportunidades.mp4
recursos/miedo.mp4
recursos/carrera.mp4
recursos/intentar.mp4
recursos/*.webp (portadas)

No se requieren YouTube, TikTok ni servicios externos para reproducir los archivos multimedia.
Las redes sociales del footer son enlaces voluntarios a los perfiles oficiales.

PRUEBA LOCAL
1. Extrae TODO el ZIP, conservando las carpetas.
2. Abre una terminal dentro de web_y_si_fracaso.
3. Ejecuta: python -m http.server 8000
4. Abre http://localhost:8000/
5. Pulsa las tarjetas de video: se abrirán en una ventana emergente.
   Cada video tiene controles nativos con sonido habilitado.
6. Pulsa la introducción para reproducir el MP3.

PUBLICACIÓN
Sube juntos index.html y recursos/ a un hosting estático con soporte de archivos MP4 y MP3 y solicitudes HTTP Range (por ejemplo Netlify).
No publiques solo index.html. El hosting puede imponer límites de tamaño por archivo o por despliegue.
El botón Compartir utiliza la URL real solo una vez publicado en una dirección pública.

NOTA SOBRE ORIGEN DEL AUDIO
El MP3 de introducción incluido fue extraído de la grabación MP4 adjuntada en la entrega anterior, dado que no se recibió un archivo MP3 separado en este turno.

La galería de carruseles muestra portadas reales; no se adjuntaron diapositivas de Instagram.
