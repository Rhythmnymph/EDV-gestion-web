# Despliegue EDV

1. GitHub: Settings → Pages → Deploy from a branch → main / (root).
2. Cloudflare: crear D1 `edv-gestion-web`. En su consola ejecutar el contenido de `schema.sql`.
3. Crear Worker `edv-gestion-web` y sustituir su código por `worker.js` (módulo ES).
4. En Bindings añadir la base D1 con nombre de variable `DB`.
5. Variables de texto: APP_ORIGIN=https://rhythmnymph.github.io y APP_URL=https://rhythmnymph.github.io/EDV-gestion-web/
6. Secretos: ADAY_PIN y DIEGO_PIN (6–12 cifras aleatorias distintas; preferiblemente 8 o más). Nunca incluirlos en GitHub.
7. Desplegar y comprobar GET /health en la URL workers.dev: debe devolver {"ok":true}.
8. Actualizar config.js con la URL HTTPS del Worker sin barra final. Probar ambos perfiles.

## Telegram (opcional)
Crear bot con @BotFather. Ambos usuarios deben iniciar una conversación con él. Obtener sus IDs de chat mediante getUpdates antes de establecer el webhook; no compartir el token ni pegarlo en GitHub. Configurar BOT_TOKEN y WEBHOOK_SECRET (secreto aleatorio de 32 o más caracteres alfanuméricos) como secretos; ADAY_CHAT_ID y DIEGO_CHAT_ID como variables. Registrar setWebhook con URL del Worker + /telegram y secret_token igual a WEBHOOK_SECRET. Probar creación por Diego y cambio de estado por Aday. Sin estos ajustes las solicitudes funcionan igualmente. Los mensajes de Telegram contienen el título y descripción de la solicitud.

## Alcance
Primera versión: solicitudes, estados, prioridades, comentarios, edición, borrado por Aday, sesión de 30 días y avisos Telegram. No incluye imágenes, PWA ni modo offline. Cambiar PIN no revoca sesiones anteriores: para revocarlas, ejecutar DELETE FROM sessions; en D1. No publicar secretos.
