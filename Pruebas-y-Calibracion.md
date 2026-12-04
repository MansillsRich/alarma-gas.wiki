# Pruebas Funcionales y Calibración — GasSafe

Resumen de las pruebas ejecutadas sobre la versión evaluada (E3) y la trazabilidad de la calibración del sensor MQ-2.

- **Tablero Trello con evidencias:** [RJP- GasSafe](https://trello.com/b/gCvgNjiK/rjp-gassafe)
- **Detalle de pruebas en el repo:** [`docs/pruebas-funcionales.md`](https://github.com/MansillsRich/alarma-gas/blob/main/docs/pruebas-funcionales.md)
- **Informe de calibración MQ-2:** [`docs/calibracion-umbral.md`](https://github.com/MansillsRich/alarma-gas/blob/main/docs/calibracion-umbral.md)

---

## 1. Casos de prueba verificados (`T1` – `T4` y `T8`)

| ID | Prueba | Condición | Resultado observado | Estado |
|---|---|---|---|---|
| **T1** | **Funcionamiento normal** | Placa ESP32 operando en aire limpio tras calentamiento de 120 s | Lecturas estables (`100–400`), envío JSON cada 2 s al dashboard y cero falsas alarmas. | **Verificada** |
| **T2** | **Detección de gas** | Exposición del MQ-2 a gas butano a ~20 cm y posterior ventilación | Lecturas entre `900–2.000` disparan buzzer local en `G19`, alerta en dashboard, Telegram y Twilio; al bajar de `550` se normaliza automáticamente. | **Verificada** |
| **T3** | **Pérdida de WiFi** | Corte temporal de la red WiFi durante operación y posterior restauración | Detección y alarma sonora local continúan operando (tareas FreeRTOS independientes); reconexión automática a WiFi y EMQX al volver la red. | **Verificada** |
| **T4** | **Corte de energía** | Desconexión y reconexión eléctrica de la placa ESP32 | Rearranque automático, doble pitido inicial, registro de `esp_reset_reason()` (`ENCENDIDO`), calentamiento de 120 s y reconexión automática. | **Verificada** |
| **T8** | **Hogar compartido (`[P15]`)** | Familiares escanean el QR del dispositivo para unirse al hogar (hasta 6 personas) | Solicitud aprobada por el titular en `hogar.php`, acceso compartido al dashboard en vivo y bloqueo al superar 6 integrantes. | **Verificada** |

---

## 2. Trazabilidad de calibración: hallazgo → `[P2]` → repetición de `T2`

1. **Hallazgo inicial:** El umbral inicial de ejemplo (`GAS_UMBRAL = 1800`) resultaba demasiado alto: con gas butano a ~20 cm el sensor marcaba entre `900` y `2.000`, arriesgando no activar la alarma ante una fuga real.
2. **Mejora `[P2]`:** A partir de mediciones reales sobre la placa ESP32 + MQ-2 (aire limpio `100–400`, butano a 20 cm `900 / 1.000 / 1.126 / 2.000`), se calibró **`GAS_UMBRAL = 700`** y **`GAS_HISTERESIS = 150`** (apagado bajo `550`). Cambio integrado en `main` y desplegado en [https://gassafe.duckdns.org](https://gassafe.duckdns.org).
3. **Repetición verificada en `[T2]`:** Con `700 / 150` cargado en la placa real, se repitieron `[T1]` (aire limpio sin falsas alarmas) y `[T2]` (detección inmediata de gas y normalización limpia), dejando únicamente `[T7]` (prueba prolongada en cocina real) como validación futura.
