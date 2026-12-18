# Fabricación

Los paquetes de fabricación no se versionan en el repo.

- **Mientras se diseña:** Gerbers, taladros, BOM, pick&place y notas para el fabricante se generan en `fabrication/draft/`, que git ignora.
- **Al liberar:** se etiqueta la revisión (`rev-P1`) y el paquete se adjunta como `.zip` a la Release de GitHub de esa etiqueta.
- Para fabricar una revisión, descarga el `.zip` de su Release: la etiqueta fija el diseño exacto.

## Perfiles de fabricante

`profiles/` guarda las reglas de DRC de cada fabricante:

- `<fabricante>-limits.kicad_dru`: mínimos que puede fabricar; violarlos es error. El `dnc_hw.kicad_dru` del proyecto es una copia del perfil activo.
- `<fabricante>-recommended.kicad_dru`: su proceso normal; por debajo, la placa cuesta más. Se revisa como advertencia antes de liberar.

**Perfil activo (P1): JLCPCB.** La BOM se exporta con el preset `JLCPCB_SMT`.

Para fabricar con PCBWay: copiar `profiles/pcbway-limits.kicad_dru` sobre `dnc_hw.kicad_dru`, exportar la BOM con el preset `PCBWay_SMT` y anotar el cambio en `docs/decisions.md`.
