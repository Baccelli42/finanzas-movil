# Actualización 1.5.0

Consulta `ACTUALIZACION-1.5.0.md` para actualizar y elegir los temas. Compatible con Central 3.4.2.

# Nuestras finanzas móvil — PWA 1.2.0

Aplicación web estática para registrar gastos diarios. Compatible con el formato móvil v1 de Nuestras Finanzas escritorio 3.1.1. No contiene registros financieros ni nombres personales reales. No necesita Node, una base de datos remota ni una cuenta de Apple Developer.

## Publicación sencilla en GitHub Pages

1. Descomprime el ZIP. Crea un repositorio público de GitHub, por ejemplo `finanzas-movil`.
2. Sube **el contenido de la carpeta** `nuestras-finanzas-movil` a la raíz del repositorio (index.html, style.css, app.js, manifest.webmanifest, sw.js y los dos iconos). No subas JSON de respaldo, catálogo privado ni gastos. Solo config-movil.json, generado mediante la exportación pública de escritorio, es opcional.
3. En Settings → Pages, elige Deploy from a branch, rama main, carpeta / (root), Save.
4. Una vez publicado, abre la URL HTTPS que muestra Pages. Mantén esa misma URL para conservar los registros locales. El código es público, pero los registros se guardan en IndexedDB de cada dispositivo, no en GitHub.

También se puede usar cualquier alojamiento estático HTTPS. En Windows, para probar en el computador, abre una terminal en la carpeta y ejecuta `python -m http.server 8000`; visita http://localhost:8000. El localhost del PC no es el del iPhone; para instalar en iOS utiliza el sitio HTTPS publicado.

## Instalar en cada iPhone

1. Abre el enlace publicado en Safari.
2. Menú Compartir → Añadir a pantalla de inicio. Activa «Abrir como app web» si aparece, y confirma.
3. Abre el icono instalado. Configura y prueba la app desde ese icono, no desde una pestaña distinta. Las instalaciones pueden tener almacenamiento separado.
4. Espera a que en Ajustes aparezca «Modo sin conexión preparado». Comprueba con modo avión que puedas cerrar/abrir la aplicación, crear un gasto de prueba y verlo en Historial; luego elimínalo.

## Configuración inicial

En escritorio 3.1.1: Configuración → Gastos desde el teléfono → Exportar catálogo para móvil. Envía el JSON de catálogo al teléfono (por ejemplo, WhatsApp) y guárdalo en Archivos. En la app móvil: Ajustes → Importar catálogo JSON, selecciona el archivo, elige quién usa ese iPhone y guarda la identificación. Alternativamente, escribe los dos nombres tal como están en el escritorio. Importar un catálogo actualizado conserva las compras del teléfono; si cambian los nombres de las personas, los gastos antiguos conservan el autor y destinatario originales. El escritorio puede rechazar nombres que ya no reconoce; evita renombrarlos mientras existan gastos pendientes.

## Uso

- Registrar: monto total en CLP, descripción obligatoria, categoría, cantidad y unidad opcionales, destinatario (Común o una persona), fecha. Los nombres se sugieren desde el catálogo y los registros locales. Al seleccionar, se recupera la categoría y la última unidad conocida, no la cantidad. Ejemplo: dos paquetes de 15 bolsas se anotan como 30 unidades. Se aceptan kg, g, L, ml y un, incluidos decimales en cantidad.
- Historial: busca, filtra por intervalo de fechas, edita y elimina gastos.
- Exportar: genera todo el historial local con identificadores UUID estables. «Compartir JSON (WhatsApp)» abre el menú nativo si el sistema admite ese archivo; elige WhatsApp y destinatario. Si no lo admite, usa «Guardar archivo JSON», localiza el archivo en Archivos/Descargas y adjúntalo como documento en WhatsApp. Cancelar el menú Compartir no borra ni marca gastos.
- Ajustes: identificación, importación de catálogo, modo oscuro, nueva categoría, solicitar almacenamiento persistente y borrar gastos locales.

## Importar en el escritorio

Descarga los archivos que enviaron ambos. Abre Nuestras Finanzas escritorio 3.1.1, conecta el JSON principal y entra en Configuración → Archivo de datos → Importar gastos móviles. Selecciona ambos archivos. Confirma los gastos nuevos. Puedes reenviar todo el historial sin duplicar: cada UUID se importa una sola vez. Las compras enviadas no se eliminan automáticamente del teléfono.

**Después de importar, el escritorio es la fuente definitiva.** Editar o eliminar en el móvil no modifica lo que ya se importó; corrige también el escritorio. El importador no acepta actualizaciones ni eliminaciones de IDs ya procesados. Las exclusiones de estimación de consumo se gestionan en escritorio. No hay sincronización en tiempo real.

## Privacidad y respaldo

La web no envía gastos a ningún servidor. El código, iconos y estilos se guardan en caché mediante service worker; los datos están en IndexedDB. El almacenamiento local del navegador no es un respaldo permanente: iOS puede eliminarlo, y cambiar dominio o borrar datos del sitio puede hacer inaccesibles los registros. Exporta a menudo. WhatsApp es un canal externo: al compartir un JSON entregas los datos a los destinatarios elegidos; conserva los archivos en un lugar privado. No publiques los JSON privados junto con la PWA. El único JSON pensado para publicación es config-movil.json; sus nombres de categorías y productos son públicos. El archivo de gastos es para importar al escritorio; esta versión móvil no ofrece restauración de gastos desde un JSON.

## Pruebas y mantenimiento

Se verificó la sintaxis JS y el flujo catálogo → compra → edición → exportación → importación real del formato en escritorio 3.1.1 → deduplicación, con Chromium y almacenamiento local simulado. No se pudo verificar la carga real por HTTP/HTTPS ni el service worker debido a las restricciones de red del entorno. Tampoco se probó Safari en un iPhone físico ni la entrega del archivo a WhatsApp. Realiza la comprobación de modo avión y de compartir antes de usarla para gastos reales.

Para publicar futuras actualizaciones, modifica los archivos y cambia el identificador CACHE en sw.js. Cierra y vuelve a abrir las instancias para activar el nuevo service worker. No cambies el origen ni el nombre de la base IndexedDB sin migración.

## Configuración automática (v1.2)

1. Actualiza la PWA existente con app.js y sw.js de esta versión. Conserva la misma URL, manifest y base IndexedDB.
2. En escritorio v3.2 abre tu archivo de datos habitual. Configuración → Gastos desde el teléfono → Configuración automática para GitHub Pages. Exporta solo categorías o categorías y productos. Revisa el archivo: los nombres publicados son visibles para cualquiera, incluso en el historial de Git. No contiene campos de identificación, montos, saldos, fechas ni movimientos.
3. Copia config-movil.json a la raíz del repositorio, junto a index.html. Si .gitignore tiene *.json, añade la excepción !/config-movil.json (al final). No publiques los demás JSON.
4. Ejecuta git add app.js sw.js config-movil.json .gitignore (omite .gitignore si no existe), git commit -m "Configuracion movil automatica", git push. Si ya actualizaste el código, basta con subir config-movil.json.
5. Después de que Pages publique, cierra las instancias de la PWA y Safari y vuelve a abrir desde el icono. Puede requerir otra apertura para activar el service worker. En Ajustes debe decir versión 1.2.0. Pulsa Actualizar configuración para comprobar. No borres la app ni sus datos.

Se consulta el archivo al iniciar, al volver al primer plano (intervalo mínimo de 30 segundos) y al recuperar conexión. La consulta manual no tiene ese intervalo. Se conserva la última configuración válida en IndexedDB si no hay conexión o si el archivo es inválido. El archivo remoto es una capa de catálogo separada: tiene prioridad de nombre e icono, se combina con las categorías y productos locales, y no altera movimientos, identidad ni tema. Quitar un elemento publicado no lo borra del historial local, ni de un catálogo privado anterior. Una categoría seleccionada en un formulario abierto se conserva para no perder la compra. Cambios de nombre que no coincidan por normalización no se fusionan automáticamente. Los gastos siguen exportándose por WhatsApp.

Pruebas de esta actualización: comprobación de sintaxis y lógica con Node, solicitudes simuladas y almacenamiento simulado. No se ha probado en iPhone ni en el GitHub Pages real.

## Tarjetas de crédito (1.4.0)
Consulta `ACTUALIZACION-1.4.0.md` para actualizar sin borrar datos y usar el interruptor de crédito opcional.
