# Decisiones

Decisiones de hardware de la placa principal (componentes, energía, protecciones, conectores).
Una línea por decisión; la más reciente arriba. Decisiones anteriores al 2026-11-30 vienen del repo único `DroneNavigationController` (etiqueta `monorepo-final`). Las de arquitectura del sistema están en el repo `dnc` y las de firmware en `dnc_fw`.
"6–11 oct" = sesión de revisión del 6 al 11 de octubre de 2026.

| Fecha | Decisión | Por qué |
|---|---|---|
| 2026-12-20 | PCB sobre la bottom plate del ZMR250 con separadores de 6 mm, sin top plate (armado del manual de referencia); contorno C (136 × 45 mm) con 4 apoyos en (±17, ±29,5); se quitan H5 y H6 | Queda centrada sobre el centro de masa, dentro de la bottom plate y sin tapar las alas de los brazos; 4 apoyos en lugar de 6 reducen el esfuerzo sobre la IMU (Bosch recomienda pocos anclajes) |
| 2026-12-20 | I2C1 compartido (BMP581 + brújula del GPS) renombrado de BARO_SCL/SDA a I2C1_SCL/I2C1_SDA, alias de bus I2C_EXT | El bus no es solo del barómetro; nombres neutros antes de pasar al PCB |
| 2026-12-20 | D5 (diodo de recirculación del TPS54331) pasa de B340A-13-F (SMA, 3 A) a Diodes PDS540-13 (PowerDI-5, 40 V 5 A, LCSC C110513), huella `Diode_SMD:D_PowerDI-5` | Con 85 °C de ambiente y ≈ 0,5 W de pérdida, el B340A llega a ≈ 158 °C con el pad mínimo (140 °C/W, máx. 150 °C); el PDS540 queda en ≈ 130 °C con pad mínimo (90 °C/W) y ≈ 110–118 °C con cobre. El B340A es la pieza del ejemplo de TI, validada en su placa de evaluación a temperatura ambiente |
| 2026-12-20 | R26 = 0 Ω (Yageo RC0603JR-070RL) entre 5V_SYS y la parte alta del divisor de realimentación (R27); anotación final corrida | Punto para medir el lazo del buck (respuesta en frecuencia), como R4 del ejemplo de TI; se reemplaza por 10–50 Ω al medir |
| 2026-12-19 | Compensación del TPS54331 recalculada para 5 V: R23 = 18 kΩ, C41 = 1,5 nF, C40 = 120 pF (antes 49,9 kΩ / 4,7 nF / 39 pF). Cruce de 19 kHz y 70° de margen con 27,3 µF reales en C44/C45 (curva DC bias de Samsung, −38 % a 5 V); ≤ 24 kHz en el peor caso (20,9 µF) | Con los valores anteriores el lazo cruzaba a ~48 kHz, sobre el máximo de 25 kHz que recomienda TI (SLVS839H, 8.2.2.7). Validación pendiente con la placa: medición del lazo o escalón de carga |
| 2026-12-19 | Polaridad inversa en P1: riesgo aceptado con prevención en el montaje (serigrafía + y − junto a J6, cable rojo y negro, medir con multímetro antes de la primera conexión). Para P2, evaluar diodo ideal (controlador + MOSFET) en el camino principal | El XT60 del cable está polarizado: la inversión solo puede ocurrir al soldar el cable; una protección de 60 A suma área, calor y costo |
| 2026-12-19 | Camino de potencia dimensionado para 30 A continuos y 60 A de pico, con cobre de 1 oz: polígonos de VIN_MTR y GND en las dos capas externas (≥ 8–10 mm cada una, unidos con vías), camino corto entre batería, R19 y pads de ESC. Opcional: polígono sin máscara con estaño | IPC-2221: 15 A por capa externa de 1 oz con 20 °C de calentamiento ≈ 8,2 mm; 1 oz es lo más económico |
| 2026-12-18 | Batería por pads (J6, cable 12 AWG soldado, huella SolderWire 4 mm²); el XT60 va en el extremo del cable, fuera de la placa. Reemplaza el XT60 vertical en el PCB | Sin conector limitando la corriente ni esfuerzos de conexión sobre el PCB; la batería se ubica donde convenga en el frame (PCB dentro del ZMR250) |
| 2026-12-18 | P1 ensamblada a mano: cautín para pasivos, SOT, LQFP y conectores; aire caliente con stencil y pasta para los LGA (BMI270, BMP581), WSON (TPS62162, TPD6F002), el pad del TPS54331, L1, L2 y el USB-C. Sin ensamble en JLCPCB (solo PCB y stencil) | Control del proceso y sin rediseño; el layout debe dejar acceso al aire caliente y alejar plásticos de esas piezas |
| 2026-12-18 | P1 se fabrica y ensambla en JLCPCB: DRC con sus límites (`dnc_hw.kicad_dru`) y BOM con el preset `JLCPCB_SMT`. Perfiles de PCBWay guardados en `fabrication/profiles/` para revisiones futuras | Ensamble con stock de LCSC; PCBWay queda listo con solo copiar su perfil y usar su preset de BOM |
| 2026-12-18 | Excepción a la regla de −40 °C en conectores estándar de drones: JST-GH (J9, J31–J33) y JST-SH (J8, y J1/J4 de SWD) de −25 a 85 °C; XT60 (J6) de −20 a 120 °C | Son el estándar de facto (Pixhawk, DJI, LiPo) y los periféricos traen esos cables; no hay equivalente compatible a −40 °C |
| 2026-12-18 | J8 con pinout DJI (1 VBAT, 2 GND, 3 TX FC, 4 RX FC, 5 GND, 6 sin conectar) en JST-SH de 6 pines; VTX aún no elegido | Compatible con DJI O3/O4 (manual del O3). Walksnail no encaja (pines 5–6 son USB). Confirmar SH frente a GH al elegir el VTX |
| 2026-12-18 | U2 pasa a STM32G0B1RBT6 (128 KB de flash; mismo pinout que la RET6) | La RET6 (512 KB) no tiene stock en LCSC; el firmware del G0B1 debe caber en 128 KB |
| 2026-12-18 | U8 con TPD6F002DSVR (−40 a 85 °C) en lugar de la versión automotriz Q1 | Cumple el rango industrial del proyecto; misma función y encapsulado; más stock y menor costo |
| 2026-12-18 | C29 (bulk de entrada, VIN_RAW) con Rubycon 35PHV470M10X16.5: híbrido de polímero, 470 µF / 35 V, ESR 11 mΩ, 2,9 A de rizado, 135 °C. Alternativa: Chemi-Con EMZS350ARA471MHA0G (8 × 10,5 mm) si falta altura | ESR cercana a la óptima para amortiguar la resonancia con los cables de batería (√(L/C) ≈ 18 mΩ) y margen de rizado frente a los ESC |
| 2026-12-18 | La PCB toma la forma de la top plate del ZMR250 y va montada dentro del frame, sobre los separadores; contorno, agujeros y alturas por definir en el diseño de la PCB | Área suficiente para XT60, pads de ESC y C29; protege la electrónica dentro de la estructura |
| 2026-12-18 | LSE (Y2, Y4; sin montar) con ECS-.327-6-34RR-TR (32,768 kHz, CL 6 pF, ESR ≤40 kΩ, 3215) y cargas de 6,8 pF C0G 0603 | Compatible con el F405 según AN2867 (tabla 7): gm crítico 0,36 µA/V frente a 0,56 µA/V; mayor margen de arranque que las opciones de 50 kΩ |
| 2026-12-17 | HSE de F405 y G0B1 con el mismo cristal: ECS-80-18-30-JGN-TR (8 MHz, CL 18 pF, ESR ≤100 Ω, C0 ≤5 pF, 5032 de 2 pads) y cargas de 27 pF C0G 0603. Alternativa: YXC X50328MSB2GI (LCSC C115962), misma huella y mismas cargas. Sin LSE (Y2 e Y4 sin montar) | gm crítico ≈0,53 mA/V frente a 1 mA/V del F405 y 1,5 mA/V del G0B1; una sola línea en la BOM; la frecuencia se verifica por MCO en el bring-up |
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
