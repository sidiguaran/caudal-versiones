# Caudal · versiones

Aquí viven las versiones de Caudal que la app puede instalar sola.

- `apk/Caudal-X.Y.apk`: cada versión, firmada con la misma llave, así que se instala encima sin perder datos.
- `latest.json`: la última versión preparada (nombre, número interno, novedades y archivo).

## Cómo llega una versión a los teléfonos

1. Se prepara aquí: se sube el APK y se actualiza `latest.json`. Nadie la ve todavía.
2. El administrador abre Caudal, va a **Ajustes › Actualizaciones › Panel**, revisa "Qué hay de nuevo" y toca **Publicar a todos**. Puede marcarla como obligatoria.
3. Cada teléfono ve el aviso al abrir la app, toca **Actualizar ahora** y Android pide confirmar **Instalar**.

Este repositorio debe ser **público** para que los teléfonos puedan descargar los APK sin contraseña. Solo contiene los instalables, no el código.
