# Fabricación

Los paquetes de fabricación no se versionan en el repo.

- **Mientras se diseña:** Gerbers, taladros, BOM, pick&place y notas para el fabricante se generan en `fabrication/draft/`, que git ignora.
- **Al liberar:** se etiqueta la revisión (`rev-P1`) y el paquete se adjunta como `.zip` a la Release de GitHub de esa etiqueta.
- Para fabricar una revisión, descarga el `.zip` de su Release: la etiqueta fija el diseño exacto.
