# Arquitectura y Hardware — GasSafe

## 1. Arquitectura general del sistema

```text
┌────────────────────────────────────┐
│  ESP32 (Hardware en el hogar)      │
│  • Sensor MQ-2 (gas, pin SP/36)    │
│  • Sensor DHT11 (clima, pin G4)    │
│  • Buzzer local (alarma, pin G19)  │
└─────────────────┬──────────────────┘
                  │ MQTT cada 2 s (autenticado por equipo)
                  ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  Servidor AWS Lightsail — https://gassafe.duckdns.org                   │
│                                                                         │
│  EMQX ──webhook local──▶ ingest.php ──▶ MariaDB                         │
│                                           ▲   │                         │
│   ┌───────────────────────────────────────┘   ▼                         │
│   │  Plataforma Web (PHP 8 + JS nativo)     bot.php (alarma-gas-bot)    │
│   │  • Dashboard en vivo (2 s)              • Alertas por Telegram      │
│   │  • Login: Acceso rápido / Google / Mail • Llamadas Twilio Voice     │
│   │  • Asistente contextual + n8n_api.php   • Comandos y consultas NLP  │
│   └─────────────────────────────────────────┴───────────────────────────┘
└─────────────────────────────────────────────────────────────────────────┘
```

- **Seguridad y desacoplamiento en el nodo:** las lecturas del sensor MQ-2 y el control del buzzer local corren en tareas FreeRTOS dedicadas (`tareaGas` y `tareaBuzzer`), independientes del estado de WiFi y MQTT.
- **Infraestructura en producción:** AWS Lightsail (Ubuntu 24.04 LTS, Apache 2, PHP 8+, MariaDB, EMQX) bajo dominio `https://gassafe.duckdns.org` con TLS Let's Encrypt.

---

## 2. Diagrama de conexiones físicas (ESP32)

![Diagrama de circuito final — Prototipo GasSafe (ESP32, montaje directo sin protoboard)](https://raw.githubusercontent.com/MansillsRich/alarma-gas/main/docs/diagrama-circuito.jpg)

Ver archivo fuente en el repositorio: [`docs/diagrama-circuito.jpg`](https://github.com/MansillsRich/alarma-gas/blob/main/docs/diagrama-circuito.jpg).

---

## 3. Componentes y tabla de pines

| Componente | Conexiones / Pines ESP32 | Alimentación y notas técnicas |
|---|---|---|
| **ESP32 DevKit (38 pines)** | Entrada **micro USB 5 V**; salida `3V3` (derivación directa) y pines `GND` dedicados | Recomendado cargador **5 V / 2 A** con cable USB corto (evita reinicios por *brownout*); el regulador interno entrega **3,3 V**. |
| **Sensor MQ-2** (gas/humo) | `AO` → **`SP` (`GPIO36`)**, `VCC` → `3V3` (derivación directa), `GND` → `GND` | Usa canal **ADC1** compatible con WiFi activo; alimentado a `3,3 V` sin divisor de voltaje; pin `DO` sin conexión. |
| **Sensor DHT11** (clima) | `out` → **`G4` (`GPIO4`)**, `+` → `3V3` (derivación directa), `-` → `GND` | Lectura de temperatura (°C) y humedad relativa (%) cada 2 s. |
| **Buzzer** (alarma local) | `+` → **`G19` (`GPIO19`)**, `-` → `GND` (junto a `G19`) | Configurable como pasivo (PWM, por defecto) o activo en `config.h`; alarma sonora local independiente de internet. |
| **Cables puente (sin protoboard)** | Derivación directa de `3V3` y conexiones directas a `GND` y GPIOs | Montaje directo sin protoboard para mayor firmeza mecánica en el prototipo final. |

---

## 4. Recomendaciones de ubicación física

- **Gas licuado (GLP):** instalar a ~30 cm del suelo (más pesado que el aire).
- **Gas natural:** instalar a ~30 cm del techo (más liviano que el aire).
- Evitar ubicarlo directamente sobre quemadores, hornos o fuentes de vapor directo.
