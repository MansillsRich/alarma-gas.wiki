# Instalación y Ejecución — GasSafe

Guía completa para preparar el entorno de desarrollo, cargar el firmware en la ESP32, operar el servidor en producción y ejecutar pruebas sin hardware físico.

- **Guía detallada en el repositorio:** [`docs/instalacion-esp32.md`](https://github.com/MansillsRich/alarma-gas/blob/main/docs/instalacion-esp32.md)
- **Firmware ESP32:** [`esp32/alarma_gas/alarma_gas.ino`](https://github.com/MansillsRich/alarma-gas/blob/main/esp32/alarma_gas/alarma_gas.ino)

---

## 1. Requisitos de software (ESP32)

- **Arduino IDE 2.x+**
- **Paquete de placas:** `esp32` (*Espressif Systems*) instalado desde el *Gestor de placas*.
- **Bibliotecas** (desde el *Administrador de bibliotecas*):
  - `PubSubClient` (*Nick O'Leary*)
  - `DHT sensor library` (*Adafruit*)
  - `Adafruit Unified Sensor` (*Adafruit*)

---

## 2. Configuración y carga del firmware ESP32

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/MansillsRich/alarma-gas.git
   cd alarma-gas
   ```
2. **Crear `config.h`:** copiar [`esp32/alarma_gas/config.ejemplo.h`](https://github.com/MansillsRich/alarma-gas/blob/main/esp32/alarma_gas/config.ejemplo.h) como `esp32/alarma_gas/config.h` (ignorado en `.gitignore`).
3. **Completar credenciales y red en `config.h`:**
   - `WIFI_SSID` y `WIFI_PASSWORD` (red **2,4 GHz**; en hotspot de iPhone activar **Maximizar compatibilidad**).
   - `MQTT_HOST`, `ID_EQUIPO` y `MQTT_CLAVE` (credenciales del equipo registradas en el panel de administración).
4. **Confirmar calibración por defecto:**
   - `GAS_UMBRAL 700`
   - `GAS_HISTERESIS 150` (normaliza bajo `550`)
   - `MQ2_CALENTAMIENTO_S 120`
5. **Compilar y subir en Arduino IDE:**
   - Abrir `esp32/alarma_gas/alarma_gas.ino`.
   - Seleccionar la placa **ESP32 Dev Module** y el puerto serie USB.
   - Subir el firmware (*Upload*).
6. **Verificar en Monitor Serie (`115200` baudios):**
   - Doble pitido inicial del buzzer en `G19`.
   - Motivo del reinicio (`esp_reset_reason()`, p. ej. `ENCENDIDO`; si aparece `BAJO_VOLTAJE`, usar cargador **5 V / 2 A** y cable USB corto).
   - Calentamiento del MQ-2 durante **120 s**.
   - Publicación JSON cada **2 s** en `alarma-gas/<ID_EQUIPO>/telemetria`.

---

## 3. Despliegue y operación del servidor (AWS Lightsail)

### Actualización tras cambios en `main`
```bash
ssh emqx
cd /var/www/alarma-gas
bash servidor/actualizar.sh
```

### Scripts principales en `servidor/`
- **Instalación desde cero:** `sudo bash servidor/instalar.sh`
- **Crear cuenta administradora:** `php servidor/crear_admin.php tu@correo.cl`
- **Activar HTTPS (DuckDNS + Let's Encrypt):** `sudo bash servidor/https.sh gassafe.duckdns.org tu@correo.cl`
- **Configurar bot de Telegram:** `sudo bash servidor/telegram.sh TOKEN_DE_BOTFATHER`
- **Configurar llamadas Twilio Voice:** `sudo bash servidor/twilio.sh`
- **Monitorear logs:** `sudo journalctl -u alarma-gas-bot -f` y `sudo tail -n 50 /var/log/apache2/alarma-gas-error.log`

---

## 4. Simulación y pruebas sin hardware físico

```bash
# Simular placa ESP32 publicando por MQTT
python3 -m venv ~/.venvs/alarma-gas
~/.venvs/alarma-gas/bin/pip install paho-mqtt
~/.venvs/alarma-gas/bin/python herramientas/simular_esp32.py --usuario tester --clave 'CLAVE_DE_TESTER'

# Probar llamada de emergencia Twilio Voice
php herramientas/probar_llamada_twilio.php +569XXXXXXXX
```
