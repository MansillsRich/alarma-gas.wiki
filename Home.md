# GasSafe — Documentación Técnica (E3)

**GasSafe** es una plataforma IoT de detección temprana de fugas de gas y monitoreo ambiental del hogar, diseñada con foco especial en la protección de adultos mayores que viven solos.

- **Asignatura:** Programación Robótica (TINF1121V — Universidad Católica de Temuco)
- **Alcance de seguridad:** el dispositivo **detecta fugas de gas, emite alarma sonora local independiente de internet y notifica de inmediato** a la familia (dashboard en vivo, Telegram y llamadas Twilio Voice); no corta físicamente la llave de paso del gas.

---

## Enlaces principales

- **Plataforma en producción:** [https://gassafe.duckdns.org](https://gassafe.duckdns.org)
- **Repositorio de código:** [https://github.com/MansillsRich/alarma-gas](https://github.com/MansillsRich/alarma-gas)
- **Tablero Trello y pruebas:** [RJP- GasSafe](https://trello.com/b/gCvgNjiK/rjp-gassafe)
- **Firmware ESP32:** [`esp32/alarma_gas/alarma_gas.ino`](https://github.com/MansillsRich/alarma-gas/blob/main/esp32/alarma_gas/alarma_gas.ino)
- **Plataforma web y backend:** [`servidor/`](https://github.com/MansillsRich/alarma-gas/tree/main/servidor)
- **Informe técnico EV3:** [`docs/Informe - Detector de gas con monitoreo remoto (E3, 4 dic) (1).pdf`](https://github.com/MansillsRich/alarma-gas/blob/main/docs/Informe%20-%20Detector%20de%20gas%20con%20monitoreo%20remoto%20%28E3,%204%20dic%29%20%281%29.pdf)
- **Presentación EV3:** [`docs/presentacion-ev3.pptx`](https://github.com/MansillsRich/alarma-gas/blob/main/docs/presentacion-ev3.pptx)

---

## Contenido de esta Wiki

1. **[[Arquitectura y Hardware|Arquitectura-y-Hardware]]** — Diagrama de arquitectura del sistema, diagrama de conexiones del prototipo ESP32 y tabla de pines/componentes.
2. **[[Instalación y Ejecución|Instalacion-y-Ejecucion]]** — Requisitos de software, configuración y carga del firmware ESP32, despliegue del servidor y simulación sin hardware físico.
3. **[[Pruebas y Calibración|Pruebas-y-Calibracion]]** — Casos de prueba verificados (`T1–T4` y `T8`), trazabilidad del hallazgo inicial → mejora `[P2]` → repetición de `T2`, y enlace al tablero Trello.

---

## Equipo

- **Richard Mansilla**
- **Jorge Mendoza**
- **Pedro Huaiquiche**
