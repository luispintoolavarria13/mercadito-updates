# Mercadito updates

Archivo público que consulta la app **Mercadito** al abrir para saber si hay una versión nueva.

## `version.json`

- `version`: última versión disponible.
- `url`: enlace de descarga (ficha de Uptodown).
- `notes`: novedades que se muestran en el aviso.

La app compara `version` con la versión instalada. Si es mayor, muestra un aviso con **Cancelar** y **Actualizar**; Actualizar abre la ficha de Uptodown. El aviso se muestra una vez por versión.

Para publicar una actualización, edita `version.json` y haz commit en `main`.
