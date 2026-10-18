# Decisiones

Una línea por decisión; la más reciente arriba. Detalle y descartes: historial de git (`git log`, versión antigua de `docs/RESUMEN_PROYECTO_DNC.md`).
"6–11 oct" = sesión de revisión del 6 al 11 de octubre de 2026.

| Fecha | Decisión | Por qué |
|---|---|---|
| 2026-10-18 | Firmware nombrado por función: `dnc_flight` (MCU de vuelo, hoy STM32F405) y `dnc_mission` (supervisión y misión, hoy STM32G0B1), en `firmware/<nombre>/<nombre>.ioc`; snake_case, prefijo `dnc_`, nombres de código en inglés; versión por etiquetas de git | El nombre sobrevive a un cambio de MCU y refleja la arquitectura vuelo / misión |
| 2026-10-18 | Pinout y DMA del F405 validados en CubeMX: 11 peticiones de DMA sin conflicto; DShot con un solo stream (`TIM5_UP` en burst); TX de las USART por interrupción | Libera el DMA1 y evita el choque de `USART3_TX` con SPI2 |
| 2026-10-18 | Reloj del F405: HSE 8 MHz, PLL M=4 / N=168 / P=2 / Q=7 → 168 MHz y 48 MHz exactos; APB1 42 MHz, APB2 84 MHz | VCO de 336 MHz (múltiplo común de 168 y 48), entrada del PLL a 2 MHz para menor jitter; divisiones exactas para DShot y CRSF |
| 2026-10-14 | GPS en la USART1 del F405 (antes DEBUG): el conector DEBUG pasa a ser el conector GPS; consola por USB CDC / RTT; el G0B1 escucha la salida del GPS (+ PPS) | Opción de menor riesgo: sin cambios de pines ni de DMA en el F405; el G0 puede validar tramas y etiquetar disparos de cámara |
| 2026-10-14 | Reparto "opción A": ELRS, VTX y GPS en UARTs del F405; el G0B1 solo con funciones de firmware propio | Betaflight/INAV/ArduPilot leen RC, GPS y OSD solo del MCU principal; la ruta de control no pasa por el coprocesador (punto único de falla y latencia) |
| 2026-10-14 | G0B1 = supervisor y carga útil: watchdog externo del F405, monitor de energía redundante, disparo de cámara/gimbal, LEDs direccionables, LiDAR y expansión | La carga del F405 es el lazo de control; su recurso escaso son los streams DMA y las UARTs, no la CPU |
| 2026-10-14 | Brújula del GPS en I2C1, compartido con el BMP581 | el I2C2 del F405 comparte pines con la USART3 del ELRS; compartir baro y brújula es habitual en F405. Conector del GPS con ESD y R serie |
| 2026-10-14 | Video digital (conector estilo DJI, 6 pines) alimentado desde VBAT filtrado | Una UART (MSP DisplayPort), sin video en la placa, bajo costo |
| 2026-10-14 | OSD analógico (AT7456E) como placa hija futura, en SPI2 compartido + `OSD_CS` reservado | No encarece el MVP1 y el F405 no tiene otro SPI libre |
| 2026-10-14 | IMU ST ISM6HGK256X evaluada, no adoptada en el MVP1 | Sin soporte en firmware de vuelo ni stock en LCSC; candidata para v2 |
| 2026-10-12 | Pads de potencia ESC THT + ESD (USBLC6-4SC6) en MTR1–4 | Cable de 16 AWG (~15 A por ESC en el MVP1); las señales MTR salen de la placa |
| 2026-10-12 | TVS SMBJ18A unidireccional (antes SMBJ26CA) | Clamp de 29,2 V, por debajo del máximo absoluto de 30 V del TPS54331 |
| 2026-10-12 | INA169 alimentado desde 3V3_SYS | Su salida no debe superar 3,3 V (entrada ADC del F405) |
| 2026-10-12 | 3V3_SYS con buck TPS62162 (antes LDO AP2112K) | El LDO disipaba ~0,5 W en SOT-23-5 |
| 2026-10-12 | 3V3_SEN (LP5907) habilitado por el PG del TPS62162 | Secuencia: sensores después de 3V3_SYS |
| 2026-10 | MVP1 solo 4S; 6S pospuesto | El TPS54331 llega a 28 V; 6S exige buck de 60 V, TVS de ~28 V y capacitores de 50 V |
| 2026-10 | Huecos de montaje aislados de la red de potencia | El frame de carbono es conductor (riesgo de corto) |
| 2026-10 | Conectores JST-SH + pads redundantes; batería, ESC y RC solo en pads | Modularidad sin perder confiabilidad en vuelo agresivo |
| 6–11 oct | Receptor ELRS/CRSF por UART (UART del G0B1 reemplazada por el F405 el 2026-10-14); fuera nRF24L01, ATmega328P y LM358 | Estándar, con telemetría |
| 6–11 oct | Se mantiene el STM32G0B1 (rol redefinido el 2026-10-14) | Decisión del autor |
| 6–11 oct | OLED eliminado → conector de expansión I2C2/UART | No aporta en vuelo |
| 6–11 oct | Barómetro en I2C propio (reemplazada el 2026-10-14: comparte con la brújula) | Evitar latencia y bloqueos del bus compartido con el OLED, ya eliminado |
| 6–11 oct | MicroSD por SDIO 4 bits | Blackbox más rápido; elimina el 74AHC1G125 del bus SPI |
| 6–11 oct | Motores en TIM5 (ver [pinout](pinout.md)) | Liberar los pines del SDIO (antes compartidos con los motores) |
| 6–11 oct | Barómetro Bosch BMP581 | Activo, bajo ruido, en LCSC; DPS310/BMP388/LPS22/SPL06 descartados (stock u obsolescencia) |
| 6–11 oct | Protección SD: TPD6F002 + ESD5Z3.3 | ESD + EMI + R serie en un solo WSON, −40…125 °C, en LCSC |
| 6–11 oct | Buzzer piezo SMD CPT-12123 en placa | 5 mA, menos ruido en 5V_SYS y menos vibración hacia la IMU |
| 6–11 oct | Reglas de compra: LCSC + DigiKey/Mouser, −40…85 °C, sin BGA, solo partes activas | Ensamble JLCPCB con segunda fuente y grado industrial |
