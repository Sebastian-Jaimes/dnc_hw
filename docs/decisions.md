# Decisiones

Decisiones de hardware de la placa principal (componentes, energía, protecciones, conectores).
Una línea por decisión; la más reciente arriba. Decisiones anteriores al 2026-11-30 vienen del repo único `DroneNavigationController` (etiqueta `monorepo-final`). Las de arquitectura del sistema están en el repo `dnc` y las de firmware en `dnc_fw`.
"6–11 oct" = sesión de revisión del 6 al 11 de octubre de 2026.

| Fecha | Decisión | Por qué |
|---|---|---|
| 2026-12-12 | Flasheo del F405 por SWD (J1); sin botón BOOT ni DFU por hardware. BOOT1 con R8 a 3V3 montada y R9 a GND sin montar; para habilitar DFU basta montar R9, quitar R8 y llevar BOOT0 a 3V3 | SWD es la vía de desarrollo y recuperación; la placa no necesita un pulsador más |
| 2026-12-12 | Rieles visibles en la jerarquía: puerto jerárquico en el borde superior de cada hoja + etiqueta local; sin símbolos de potencia globales salvo GND | Trazabilidad de la energía en PDF e impreso |
| 2026-12-12 | Hoja raíz con un bus por interfaz (alias de bus) | Esquema legible; los nombres de red no cambian |
| 2026-12-12 | Enlace SPI F405↔G0B1 (PB12–PB15 ↔ PA4–PA7) con LINK_IRQ y NRST_F4 | Pinout validado en CubeMX |
| 2026-12-07 | Conectores del G0B1 en una hoja propia, `interface-g0b1` | Cada MCU con su hoja de conectores |
| 2026-10-14 | Brújula del GPS en I2C1, compartido con el BMP581 | el I2C2 del F405 comparte pines con la USART3 del ELRS; compartir baro y brújula es habitual en F405. Conector del GPS con ESD y R serie |
| 2026-10-14 | Video digital (conector estilo DJI, 6 pines) alimentado desde VBAT filtrado | Una UART (MSP DisplayPort), sin video en la placa, bajo costo |
| 2026-10-14 | OSD analógico (AT7456E) como placa hija futura, en SPI2 compartido + `OSD_CS` reservado | No encarece el MVP1 y el F405 no tiene otro SPI libre |
| 2026-10-14 | IMU ST ISM6HGK256X evaluada, no adoptada en el MVP1 | Sin soporte en firmware de vuelo ni stock en LCSC; candidata para v2 |
| 2026-10-12 | Pads de potencia ESC THT + ESD (USBLC6-4SC6) en MTR1–4 | Cable de 16 AWG (~15 A por ESC en el MVP1); las señales MTR salen de la placa |
| 2026-10-12 | TVS SMBJ18A unidireccional (antes SMBJ26CA) | Clamp de 29,2 V, por debajo del máximo absoluto de 30 V del TPS54331 |
| 2026-10-12 | INA169 alimentado desde 3V3_SYS | Su salida no debe superar 3,3 V (entrada ADC del F405) |
| 2026-10-12 | 3V3_SYS con buck TPS62162 (antes LDO AP2112K) | El LDO disipaba ~0,5 W en SOT-23-5 |
| 2026-10-12 | 3V3_SEN (LP5907) habilitado por el PG del TPS62162 | Secuencia: sensores después de 3V3_SYS |
| 2026-10 | Huecos de montaje aislados de la red de potencia | El frame de carbono es conductor (riesgo de corto) |
| 2026-10 | Conectores JST-SH + pads redundantes; batería, ESC y RC solo en pads | Modularidad sin perder confiabilidad en vuelo agresivo |
| 6–11 oct | OLED eliminado → conector de expansión I2C2/UART | No aporta en vuelo |
| 6–11 oct | Barómetro en I2C propio (reemplazada el 2026-10-14: comparte con la brújula) | Evitar latencia y bloqueos del bus compartido con el OLED, ya eliminado |
| 6–11 oct | MicroSD por SDIO 4 bits | Blackbox más rápido; elimina el 74AHC1G125 del bus SPI |
| 6–11 oct | Motores en TIM5 (ver el pinout en el repo `dnc`, `docs/interfaces/pinout.md`) | Liberar los pines del SDIO (antes compartidos con los motores) |
| 6–11 oct | Barómetro Bosch BMP581 | Activo, bajo ruido, en LCSC; DPS310/BMP388/LPS22/SPL06 descartados (stock u obsolescencia) |
| 6–11 oct | Protección SD: TPD6F002 + ESD5Z3.3 | ESD + EMI + R serie en un solo WSON, −40…125 °C, en LCSC |
| 6–11 oct | Buzzer piezo SMD CPT-12123 en placa | 5 mA, menos ruido en 5V_SYS y menos vibración hacia la IMU |
| 6–11 oct | Reglas de compra: LCSC + DigiKey/Mouser, −40…85 °C, sin BGA, solo partes activas | Ensamble JLCPCB con segunda fuente y grado industrial |
