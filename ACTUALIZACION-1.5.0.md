# Finanzas Móvil 1.5.0 · Apariencia

Compatible con Finanzas Central 3.4.2. Los formatos de intercambio JSON v1/v2 y los catálogos v1 se mantienen.

## Actualizar
1. Exporta los gastos de cada teléfono como respaldo.
2. Reemplaza los archivos del repositorio existente con este ZIP, conservando tu `config-movil.json` personalizado. Mantén la misma URL y directorio.
3. Publica en GitHub Pages. Abre con internet, cierra todas las ventanas/pestañas de la PWA y vuelve a abrir para que se active el service worker 1.5.0. Comprueba la versión en Ajustes.
4. No borres datos del sitio ni desinstales la app. IndexedDB conserva el nombre y esquema previos.

## Apariencia
En Ajustes → Apariencia puedes seleccionar Violeta clásico, Océano, Bosque, Terracota, Baya, Nórdico o Menta y grafito. Los modos claro/oscuro son independientes; el botón superior también alterna el modo. La paleta y el modo se guardan en el teléfono, no en los JSON financieros, y funcionan sin conexión. Los iconos instalados de la PWA conservan su diseño original.

## Créditos y sincronización
El interruptor de crédito sigue apagado para cada gasto nuevo y conserva su valor al editar. No se registran cuotas. Los abonos, cupos y conciliaciones de deuda se administran en la central. Importa el catálogo privado si necesitas seleccionar entre varias tarjetas; no lo publiques. Los IDs ya importados no se actualizan al reimportar: corrige también en la central.
