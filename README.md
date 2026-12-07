# Jarvis Home v1.1
Panel web para iPhone 6 (iOS 12), sin dependencias ni compilación.

## Publicar
1. Crear repositorio público `jarvis-home` en GitHub (no subir información privada).
2. Subir index.html, style.css, app.js e icon.png a la raíz de la rama main.
3. Settings > Pages > Deploy from a branch > main / (root) > Save.
4. Abrir la URL que GitHub Pages indique en Safari del iPhone.
5. Compartir > Añadir a pantalla de inicio. Abrir el acceso directo y girar horizontalmente.
6. Ajustes > Pantalla y brillo > Bloqueo automático > Nunca, si está disponible. Acceso guiado opcional (Ajustes > General > Accesibilidad en iOS 12).

El reloj usa la hora local configurada en el iPhone (configurar Chile). Clima de Parral mediante Open-Meteo, actualizado cada 15 minutos mientras la página esté activa. Agenda manual guardada en localStorage del navegador, no sincronizada ni respaldada. No almacenar información sensible. El modo nocturno se activa entre 22:00 y 07:00; botón lunar permite cambiarlo temporalmente. No se informa el porcentaje de batería porque Safari no ofrece acceso fiable a ese dato. Sin conexión puede fallar la carga de la página o clima. La voz depende de las capacidades del navegador. Revisar estado de batería antes de uso continuo.

Se han evitado APIs modernas y CSS Grid para favorecer Safari antiguo; no se ha probado en un iPhone físico. Las condiciones de Open-Meteo permiten uso gratuito no comercial según su documentación; revisar si cambia el uso.

## Actualizaciones
Las mejoras se publicarán en la rama main, conservando la compatibilidad con iOS 12.

## Funciones v1.1
Menú ☰: radio por URL HTTPS directa, accesos a radios chilenas, RSS sujeto a CORS y accesos alternativos, importación ICS de eventos simples (sin recurrencias ni TZID), enlaces Google/Outlook Calendar, modo velador, marco digital con fotos locales temporales, asistente de comandos locales con síntesis de voz si está disponible, acceso a Home Assistant HTTPS y temas Jarvis/Apple/Alexa. No hay sincronización OAuth, IA conversacional integrada, escucha permanente ni control directo de dispositivos. No se guardan tokens ni se suben fotos. Pendiente de prueba física en iOS 12.
