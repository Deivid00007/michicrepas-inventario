# MichiCrepas Inventario (PWA Offline)

## Qué es
Una app web instalable (PWA) para iPhone que funciona **SIN internet** y guarda todo **localmente** (en tu celular).
Incluye:
- Buscar (lupa)
- + / − por producto
- Colores por cantidad (rojo 0–1, naranja 2, verde 3+)
- Marcar "Es paquete"
- Costo por producto y total del inventario
- Vista de "bajos"
- Exportar/Importar JSON

## Importante sobre notificaciones en iPhone
iOS no permite notificaciones locales programadas desde una PWA sin un servidor de Push.
Esta versión muestra alertas y puede mostrar notificaciones **solo cuando la app está abierta**.
Si quieres notificaciones reales en segundo plano, puedo convertir esto en app nativa (Swift) o agregar un servidor push.

## Cómo publicarla GRATIS (GitHub Pages)
1) Crea una cuenta en GitHub
2) Crea un repo llamado por ejemplo: `michicrepas-inventario`
3) Sube TODO el contenido de esta carpeta (index.html, manifest.json, service-worker.js, assets/)
4) Ve a Settings > Pages
   - Source: Deploy from a branch
   - Branch: main / root
5) Te dará un link. Abre ese link desde Safari en tu iPhone.
6) Safari > Compartir > “Añadir a pantalla de inicio”

## Cómo usar sin internet
Después de abrirla una vez, ya queda cacheada.
Apaga datos/WiFi y sigue funcionando.

## Backup
Usa Exportar para guardar un JSON (por ejemplo en Archivos / iCloud) y luego Importar para restaurar.
