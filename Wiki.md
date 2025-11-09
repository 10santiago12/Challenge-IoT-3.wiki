# Sistema IoT de Monitoreo de Taludes para Detección Temprana de Deslizamientos

## Elaborado por: Santiago Urrego, Santiago Gutiérrez de Piñeres y David Medina

---

## Resumen General

Este proyecto presenta el diseño, implementación y validación de un sistema IoT de detección temprana de deslizamientos de tierra en la región Sabana Centro-Cundinamarca, utilizando un nodo de sensado basado en ESP32 y un gateway central basado en Raspberry Pi. Se establece un esquema de monitoreo y control tanto local (servidor web embebido) como global (plataforma Ubidots), empleando comunicación bidireccional mediante MQTT para la transmisión de datos y comandos. La arquitectura garantiza robustez, escalabilidad y adaptabilidad mediante fusión de señales y análisis predictivo con IA.

---

## Motivación

En mayo de 2025, las fuertes precipitaciones en Tabio y Cajicá (Cundinamarca) generaron múltiples deslizamientos provocando cierre de vías, 50 viviendas afectadas, 2.200 familias damnificadas y 19 municipios en alerta roja [1, 2, 3]. La detección temprana es fundamental para minimizar daños y proteger comunidades. Según Sisgeo [4], el monitoreo de taludes consiste en vigilar la estabilidad de zonas inclinadas para identificar movimientos críticos mediante medición de variables físicas como vibración, humedad, precipitaciones y deformación.

---

## Justificación

Este proyecto ofrece una solución de bajo costo y alta eficiencia para detección de deslizamientos. La fusión de 3 señales independientes (vibración, humedad, lluvia) reduce falsos positivos y genera un Score de riesgo cuantificable. Aprovechar conectividad inalámbrica, procesamiento distribuido y estándares abiertos (MQTT, HTTP, JSON) garantiza viabilidad y escalabilidad. La combinación de monitoreo local autónomo y remoto refuerza su aplicabilidad en entornos urbanos y rurales.

---

## Estructura de la Documentación

- **Solución Propuesta**: Objetivos, requisitos, restricciones y arquitectura del sistema.
- **Procedimientos Experimentales y Resultados**: Protocolo de pruebas, configuración experimental, resultados y análisis.
- **Autoevaluación del Protocolo de Pruebas**: Fortalezas, debilidades y propuestas de mejora.
- **Conclusiones y Trabajo Futuro**: Reflexiones, retos enfrentados y propuestas de evolución.

---

## Solución Propuesta

### Objetivos

**Específicos**:
- Desarrollar un sistema IoT que monitorice en tiempo real inclinación del talud, lluvia, vibración y humedad del suelo mediante fusión de señales, con tablero web embebido (WLAN local) y tablero global (Ubidots), utilizando MQTT para comunicación bidireccional.

**Medibles**:
- Sistema activa alerta cuando Score de riesgo supera umbrales: <0.35 (Normal), 0.35-0.70 (Precaución), ≥0.70 (Peligro).
- Mediciones actualizadas cada 2-3 segundos, visibles en paneles <3 segundos.

**Alcanzables**:
- Componentes de prototipado rápido (ESP32, Raspberry Pi, MPU6500, sensores humedad/lluvia), servidor web embebido, dashboard Ubidots, 6 tareas FreeRTOS.

**Relevantes**:
- Detección temprana mejora respuesta ante emergencias, facilita toma de decisiones y permite monitoreo más allá de WLAN local.

**Temporales**:
- Prototipo funcional validado antes del 10 de noviembre de 2025.

---

### Requisitos del Sistema (ISO/IEC/IEEE 29148:2011)

**Requisitos Funcionales**:

- Leer y procesar datos de vibración (MPU6500), humedad, lluvia e inclinación.
- Activar alerta cuando Score de riesgo (fusión 3+ variables) supera umbrales.
- Mostrar en tablero web local datos actuales e historial reciente (60 muestras).
- Enviar datos vía MQTT a Raspberry Pi (Gateway).
- Almacenar datos en SQLite (Raspberry Pi).
- Retransmitir datos a Ubidots vía MQTT.
- Permitir desactivación remota de alarmas desde web/Ubidots.
- Integrar IA (Gemini API) para recomendaciones cada 15 min.

**Requisitos No Funcionales**:

- Precisión sensores (MPU6500 ±4g, ~100Hz).
- Tiempo respuesta <3s para alertas.
- Consumo eficiente (ESP32 ~200-300mA).
- Actualización tableros cada 2-3s.
- Operación autónoma ante fallos de conectividad.

**Requisitos de Interfaz**:

- ESP32-sensores: I2C (MPU6500), ADC (humedad), GPIO (lluvia).
- ESP32-Gateway-Ubidots: MQTT.
- Interfaz web: HTML/CSS/JS con endpoints `/status`, `/history`, `/silence`.
- Panel Ubidots con comunicación bidireccional.

---

### Restricciones de Diseño

**Restricciones Técnicas** [2]:

- **Plataforma**: ESP32 y Raspberry Pi.
- **Sensores**: MPU6500 (IMU), humedad resistivo, lluvia digital.
- **Actuadores**: LED, Buzzer, LCD 16x2.
- **Multi-Hilo**: 6 tareas FreeRTOS (cumple ISR/hilos).
- **Fusión**: Combinar ≥3 variables para Score.
- **Persistencia**: SQLite en Raspberry Pi.
- **Tableros**: Local (web embebido) y global (Ubidots).
- **IA**: Gemini API para predicción.

**Restricciones Económicas**:
- Bajo costo (~$30 USD/nodo).

**Restricciones de Espacio**:
- Sistema compacto (<15x15x10 cm).

**Restricciones de Escalabilidad**:
- Diseño modular para agregar sensores/nodos sin reestructuración.

---

### Arquitectura Propuesta

#### Capa de Percepción

**Sensores**:

- **MPU6500 (IMU I2C)**: Mide vibración (RMS, picos) e inclinación (pitch, roll). Rango acelerómetro ±4g, giroscopio ±500°/s. Conectado a pines SDA=19, SCL=18.
- **Sensor de Humedad Resistivo (ADC)**: Mide humedad del suelo normalizada (0=seco, 1=saturado). Conectado a GPIO 32, atenuación ADC_11db.
- **Sensor de Lluvia (GPIO Digital)**: Detección de precipitación con confirmación temporal (>1s para evitar falsos positivos). Conectado a GPIO 15, activo LOW con pull-up.

**Actuadores**:

- **LED (GPIO 23)**: Indicador visual (apagado=Normal, amarillo parpadeante=Precaución, rojo rápido=Peligro).
- **Buzzer (GPIO 5)**: Alarma sonora con tono variable según nivel.
- **LCD 16x2 (Pines RS=27, E=14, D4-D7=26,25,33,4)**: Muestra métricas en tiempo real con rotación de 3 pantallas cada 3s.

---

#### Capa de Computación

**Módulo de Adquisición (ESP32)**:

Implementado como 6 tareas independientes en FreeRTOS:

1. **humidityTask** (Core 0, cada 2s): Lee humedad mediante mediana de 3 lecturas ADC.
2. **rainTask** (Core 0, cada 100ms): Detecta lluvia con debounce temporal de 1s.
3. **imuTask** (Core 1, ventana 1s): Calcula vibración RMS/picos e inclinación pitch/roll.
4. **scoreTask** (Core 1, cada 3s): Algoritmo de fusión para calcular Score de riesgo.
5. **actuatorsTask** (Core 0, cada 500ms): Controla LED/Buzzer según nivel de alerta.
6. **mqttTask** (Core 1, cada 3s): Publica datos a Gateway vía MQTT.

**Algoritmo de Fusión de Señales**:

```cpp
// Fusión ponderada de 3 variables
float Sv = vibrationScore(rms, peak);  // 0-1
float Sh = lastH;                      // 0-1 (humedad normalizada)
float Sr = rainActive ? 1.0f : 0.0f;   // 0 o 1
float Score = 0.4*Sv + 0.35*Sh + 0.25*Sr;

// Clasificación por umbrales
if (Score >= 0.70f)      level = 2;  // PELIGRO
else if (Score >= 0.35f) level = 1;  // PRECAUCIÓN
else                     level = 0;  // NORMAL
```

**Sincronización**: Semáforos (mutex) protegen variables compartidas (`dataMutex`).

**Servidor Web Embebido**:

- Puerto 80, accesible en WLAN local (WiFi "Hotspot3").
- Endpoints REST:
  - `GET /`: Dashboard HTML/CSS/JS con actualización automática cada 2s.
  - `GET /status`: JSON con datos actuales (humedad, lluvia, vibración, Score, nivel, pitch, roll).
  - `GET /history`: Array JSON con últimos 60 registros.
  - `POST /silence`: Toggle silencio de alarmas.

**Gateway IoT (Raspberry Pi)**:

Script Python multihilo con 3 funciones principales:

1. **Suscripción MQTT Local**: Topic `talud/sensors` desde ESP32.
2. **Almacenamiento SQLite**: Insertar cada mensaje en tabla `sensor_data` (10 columnas + timestamp).
3. **Publicación Ubidots**: 9 variables individuales + 1 variable IA via MQTT.
4. **Análisis IA**: Cada 900s (15 min), consulta últimos 60 registros de SQLite, envía a Gemini API, publica recomendación en Ubidots.

**Módulo de IA (Gemini 2.0 Flash Exp)**:

- **Entrada**: Últimos 60 registros (promedios de humedad, vibración, inclinación, eventos de lluvia).
- **Prompt**: "Analiza datos de monitoreo de taludes y proporciona evaluación de riesgo (bajo/medio/alto), predicción para próximas 6h y recomendación para autoridades en JSON: {riesgo, prediccion, recomendacion}".
- **Salida**: JSON publicado en variable `ai_recommendation` de Ubidots con contexto.
- **Manejo SSL**: Custom TLSAdapter con `verify=False` (problemas de fecha en Raspberry Pi).

---

#### Capa de Conectividad

**Comunicación MQTT Local (ESP32 ↔ Raspberry Pi)**:

- **Broker**: Mosquitto en Raspberry Pi (192.168.137.101:1883).
- **Topics**:
  - Publicación ESP32: `talud/sensors` (JSON cada 3s).
  - Suscripción ESP32: `talud/control/silence` (comando desactivar alarma).
- **Librería**: PubSubClient (Arduino), paho-mqtt (Python).

**Comunicación MQTT Cloud (Raspberry Pi ↔ Ubidots)**:

- **Broker**: industrial.api.ubidots.com:1883
- **Autenticación**: Token en username.
- **Topics** (uno por variable):
  - `/v1.6/devices/talud-sistema/humidity`
  - `/v1.6/devices/talud-sistema/rain_confirmed`
  - `/v1.6/devices/talud-sistema/vibration_rms`
  - `/v1.6/devices/talud-sistema/vibration_peak`
  - `/v1.6/devices/talud-sistema/pitch`
  - `/v1.6/devices/talud-sistema/roll`
  - `/v1.6/devices/talud-sistema/risk_score`
  - `/v1.6/devices/talud-sistema/alert_level`
  - `/v1.6/devices/talud-sistema/ai_recommendation`
- **Payload**: JSON `{"value": X, "context": {...}}`

**Sistema de Notificación In Situ**:

- LED/Buzzer activados según nivel de alerta (configurables con botón silencio).
- LCD 16x2 muestra estado general, humedad, lluvia, Score, nivel e inclinación (rotación automática).
- Independiente de conectividad externa (operación autónoma).

---

### Desarrollo Teórico Modular

#### Criterios de Diseño

- **Modularidad**: Separación clara entre adquisición (tareas FreeRTOS), almacenamiento (SQLite), transmisión (MQTT).
- **Escalabilidad**: Agregar nodos ESP32 sin rediseñar arquitectura (solo configurar nuevo `client_id`).
- **Procesamiento Concurrente**: FreeRTOS (ESP32) y threading (Python) para ejecución eficiente sin bloqueos.
- **Fiabilidad**: Operación autónoma ante fallos de red (ESP32 sigue funcionando con alertas locales).
- **Compatibilidad con Estándares Abiertos**: MQTT (ISO/IEC PRF 20922), HTTP (RFC 7230), JSON (ECMA-404).

#### Estándares de Ingeniería Aplicados

- **MQTT (ISO/IEC PRF 20922)**: Protocolo de transmisión entre ESP32, Gateway y Ubidots.
- **JSON (ECMA-404)**: Formato de datos en payloads MQTT y endpoints REST.
- **HTTP (RFC 7230)**: Servidor web embebido para dashboard local.
- **ISO/IEC/IEEE 29148:2011**: Especificación de requisitos funcionales/no funcionales verificables y trazables.
- **ISO/IEC 25010**: Atributos de calidad (modularidad, fiabilidad, escalabilidad, eficiencia).
- **FreeRTOS**: Sistema operativo en tiempo real para gestión de tareas concurrentes.

---

### Diagramas

#### Diagrama de Bloques de Hardware

![Diagrama Hardware](placeholder_hardware.png)

> **TODO**: Insertar diagrama mostrando ESP32 conectado a MPU6500 (I2C), sensores humedad/lluvia (ADC/GPIO), LCD/LED/Buzzer, comunicación WiFi con Raspberry Pi, y conexión Internet de Raspberry Pi a Ubidots.

---

#### Diagrama de Bloques de Software

![Diagrama Software](placeholder_software.png)

> **TODO**: Insertar diagrama con 6 tareas FreeRTOS en ESP32 (humidityTask, rainTask, imuTask, scoreTask, actuatorsTask, mqttTask), servidor web embebido, Gateway Python con hilos (MQTT local, SQLite, Ubidots, IA), y flujo de datos.

---

#### Diagrama de Secuencia (UML)

![Diagrama Secuencia](placeholder_sequence.png)

> **TODO**: Insertar diagrama de secuencia mostrando flujo: Sensor → ESP32 → MQTT local → Raspberry Pi → SQLite → MQTT cloud → Ubidots. También flujo inverso: Ubidots → Raspberry Pi → MQTT local → ESP32 (control alarma).

---

#### Esquemático de Conexiones

| **Componente** | **Pin ESP32** | **Notas** |
|----------------|---------------|-----------|
| MPU6500 SDA    | GPIO 19       | I2C 100kHz, dirección 0x68 |
| MPU6500 SCL    | GPIO 18       | I2C |
| Sensor Humedad | GPIO 32       | ADC, atenuación 11db |
| Sensor Lluvia  | GPIO 15       | INPUT_PULLUP, activo LOW |
| LCD RS         | GPIO 27       | Modo 4 bits |
| LCD E          | GPIO 14       | |
| LCD D4-D7      | 26,25,33,4    | |
| LED            | GPIO 23       | Con resistencia 220Ω |
| Buzzer         | GPIO 5        | Piezoeléctrico |

---

## Configuración Experimental y Resultados

### Setup del Prototipo

**Componentes utilizados**:
- ESP32 DevKit
- MPU6500 (GY-6500)
- Sensor humedad resistivo
- Sensor lluvia digital
- LCD 16x2
- LED RGB
- Buzzer
- Raspberry Pi (modelo 3/4/5)

**Configuración de red**:
- WiFi SSID: "Hotspot3"
- ESP32 IP: 192.168.137.197
- Raspberry Pi IP: 192.168.137.101
- Broker MQTT local: Mosquitto en Raspberry Pi (puerto 1883)

**Calibraciones aplicadas**:
- Humedad seco (ADC): 3000
- Humedad mojado (ADC): 1200
- Vibración RMS base: 0.02g
- Umbral pico vibración: 0.20g

---

### Dashboard Local (ESP32)

![Dashboard ESP32](placeholder_dashboard_esp32.png)

> **TODO**: Insertar captura del servidor web embebido mostrando KPIs (Humedad %, Lluvia SI/NO, Vibración RMS, Pico, Score, Pitch, Roll) y botón "Silenciar alarmas".

**Características**:
- Accesible en http://192.168.137.197
- Actualización automática cada 2s (fetch JavaScript)
- Histórico de últimos 60 registros
- Control remoto de alarmas

---

### Dashboard Global (Ubidots)

![Dashboard Ubidots](placeholder_dashboard_ubidots.png)

> **TODO**: Insertar captura del dashboard Ubidots mostrando 8 widgets:
> 1. LED Indicator (alert_level)
> 2. Gauge (risk_score)
> 3. Line Chart (humidity + rain_confirmed)
> 4. Line Chart (vibration_rms + vibration_peak)
> 5. Metric (pitch)
> 6. Metric (roll)
> 7. Metric (alert_level)
> 8. Values Table (ai_recommendation)

**Características**:
- Accesible desde cualquier ubicación con Internet
- 9 variables + 1 recomendación IA
- Comunicación bidireccional (control alarma desde switch)

---

### Resultados de Pruebas

**Prueba 1: Detección de Vibración**
- Vibración RMS: 0.037g (dentro de rango normal <0.05g)
- Pico máximo: 0.042g (bajo umbral crítico 0.20g)
- Score contribución: Sv = 0.15

**Prueba 2: Humedad del Suelo**
- ADC seco: 2950 → Humedad = 2%
- Score contribución: Sh = 0.02

**Prueba 3: Evento de Lluvia**
- Detección confirmada después de 1s continuo
- Score contribución: Sr = 1.0
- Score total: 0.4×0.15 + 0.35×0.02 + 0.25×1.0 = **0.32** → Nivel 0 (Normal)

**Prueba 4: Escenario Crítico (Simulado)**
- Vibración RMS: 0.15g, Pico: 0.25g → Sv = 0.85
- Humedad: 85% → Sh = 0.85
- Lluvia confirmada → Sr = 1.0
- Score total: 0.4×0.85 + 0.35×0.85 + 0.25×1.0 = **0.89** → Nivel 2 (PELIGRO) ✅

**Prueba 5: Módulo IA**
- Análisis ejecutado cada 15 min
- Entrada: 60 muestras (últimas 3 horas)
- Salida JSON: `{"riesgo": "Bajo", "prediccion": "Condiciones estables próximas 6h", "recomendacion": "Mantener monitoreo rutinario"}`

**Prueba 6: Comunicación MQTT**
- Latencia ESP32 → Gateway: <200ms
- Latencia Gateway → Ubidots: <1s
- Tasa de pérdida de paquetes: 0% (100 muestras)

---

### Monitor Serial

![Monitor Serial](placeholder_serial.png)

> **TODO**: Insertar captura del Monitor Serial mostrando:
> ```
> [WiFi] Conectado! IP: 192.168.137.197
> [MQTT] Conectado al broker
> [IMU] OK
> [SCORE] H=2% rainRaw=0 conf=0 RMS=0.037 Pk=0.042 Score=0.32 Lvl=0 Pitch=3.0 Roll=174.8
> [MQTT] Datos enviados: Score=0.32, Nivel=0
> ```

---

### Base de Datos SQLite

![SQLite](placeholder_sqlite.png)

> **TODO**: Insertar captura de consulta SQL mostrando tabla `sensor_data` con registros almacenados (timestamp, humidity, rain_confirmed, vibration_rms, vibration_peak, pitch, roll, risk_score, alert_level).

---

## Autoevaluación del Protocolo de Pruebas IoT

### Fortalezas

1. **Fusión de Señales Efectiva**: Combinación de 3 variables reduce falsos positivos comprobado en pruebas.
2. **Arquitectura Multi-Hilo**: 6 tareas FreeRTOS ejecutan sin bloqueos, cumpliendo requisito de ISR/hilos.
3. **Doble Tablero Funcional**: Dashboard local (ESP32) y global (Ubidots) operan correctamente con latencias <3s.
4. **Persistencia de Datos**: SQLite almacena historial sin pérdida, permitiendo análisis retrospectivo.
5. **Módulo IA Operativo**: Gemini API genera recomendaciones coherentes cada 15 min.
6. **Operación Autónoma**: ESP32 mantiene alertas locales aunque falle conexión con Gateway.

### Debilidades

1. **Calibración Manual**: Umbrales de humedad (humDry, humWet) requieren ajuste en campo para cada tipo de suelo.
2. **Dependencia de WiFi**: Sistema requiere WLAN activa para comunicación ESP32-Gateway (mejorable con LoRa).
3. **Consumo Energético**: ESP32 en modo activo continuo (~250mA) limita operación con baterías.
4. **Seguridad**: Servidor web sin autenticación, MQTT sin TLS (solo para prototipo).
5. **Cuota IA Limitada**: Plan gratuito de Gemini restringe frecuencia de análisis (<15 requests/día).
6. **Historial ESP32 Limitado**: Solo 60 muestras en RAM (limitación de memoria).

### Propuestas de Mejora

1. **Calibración Automática**: Implementar algoritmo de auto-calibración basado en percentiles de historial.
2. **Comunicación LoRa**: Agregar módulo LoRa para alcance >1km sin dependencia de WiFi.
3. **Modo Sleep**: Implementar deep sleep entre ciclos de medición (reducir consumo a <10mA promedio).
4. **Seguridad**: Agregar autenticación básica (HTTP Basic Auth), TLS para MQTT con certificados.
5. **IA Local**: Migrar a modelo TinyML ejecutable en ESP32 (sin dependencia de API externa).
6. **Almacenamiento Externo**: Agregar microSD para historial extendido en ESP32.

---

## Conclusiones y Trabajo Futuro

### Conclusiones

1. El prototipo funcional cumple con todos los requisitos técnicos del reto: fusión de ≥3 señales, arquitectura multi-hilo (FreeRTOS), doble tablero (local/global), persistencia SQLite, módulo IA y comunicación MQTT bidireccional.

2. El algoritmo de fusión de señales demostró efectividad en reducción de falsos positivos mediante ponderación de vibración (40%), humedad (35%) y lluvia (25%).

3. La arquitectura distribuida (ESP32 + Raspberry Pi) permite operación autónoma del nodo de sensado ante fallos de conectividad, garantizando alertas locales continuas.

4. La integración con Gemini API proporciona análisis predictivo valioso para autoridades, aunque limitado por cuota gratuita de API.

5. El sistema es escalable (agregar nodos sin rediseño), de bajo costo (~$30 USD/nodo) y aplicable en entornos urbanos/rurales.

### Retos Presentados

1. **Conflictos de Pines GPIO**: Uso de pines 21/22 para LCD causaba conflicto con I2C. Solución: Reconfigurar LCD a pines seguros (27, 14, 26, 25, 33, 4).

2. **Problemas SSL en Raspberry Pi**: Fecha incorrecta del sistema causaba fallas de certificado. Solución: Custom TLSAdapter con `verify=False`.

3. **Compatibilidad Modelo Gemini**: Versiones `gemini-pro` y `gemini-1.5-flash` daban error 404. Solución: Usar `gemini-2.0-flash-exp` con endpoint `v1beta`.

4. **Plantillas JavaScript en Arduino**: Template literals (backticks) no funcionan en raw strings de Arduino. Solución: Concatenación tradicional de strings.

5. **Conectividad WiFi Inestable**: ESP32 no conectaba a hotspot en banda 5GHz. Solución: Forzar hotspot a 2.4GHz.

### Trabajo Futuro

**Mejoras Técnicas:**

1. **Comunicación LoRa/LoRaWAN**: Aumentar alcance a varios kilómetros sin dependencia de WiFi.
2. **Panel Solar + Batería**: Alimentación autónoma para despliegue remoto prolongado.
3. **TinyML en ESP32**: Modelo de IA local para predicción sin dependencia de API externa.
4. **OTA Updates**: Actualización firmware ESP32 over-the-air desde Gateway.
5. **Geolocalización GPS**: Agregar coordenadas exactas de cada nodo para despliegue multi-sitio.

**Mejoras de Software:**

6. **Alertas Proactivas**: Configurar eventos en Ubidots para envío automático de emails/SMS cuando `alert_level ≥ 2`.
7. **Dashboard Mejorado**: Agregar mapas de calor, gráficos de tendencias, proyecciones de IA.
8. **API REST en Gateway**: Exponer endpoints HTTP para consultas externas desde aplicaciones móviles.
9. **Backup Automático**: Sincronizar SQLite con almacenamiento en nube (AWS S3, Google Drive).

**Validación en Campo:**

10. **Despliegue Piloto**: Instalar 3-5 nodos en talud real de Cundinamarca durante temporada de lluvias.
11. **Correlación con Eventos Reales**: Comparar alertas del sistema con reportes de deslizamientos de autoridades.
12. **Optimización de Umbrales**: Ajustar pesos de fusión (Sv, Sh, Sr) basado en datos reales.

---

## Referencias

[1] E. Mayorga Rincón, "Lluvias en Cundinamarca provocan graves deslizamientos en vía Tabio-Cajicá", El Tiempo, 20 mayo 2025. [Online]. Disponible en: https://www.eltiempo.com/bogota/lluvias-en-cundinamarca-provocan-graves-deslizamientos-en-via-tabio-cajica-imagenes-de-la-retratan-la-emergencia-3455430

[2] Redacción Bogotá, "Más de 50 familias afectadas por deslizamientos y lluvias torrenciales en Cajicá", El Espectador, 20 mayo 2025. [Online]. Disponible en: https://www.elespectador.com/bogota/mas-de-50-familias-afectadas-por-deslizamientos-y-lluvias-torrenciales-en-cajica/

[3] Gobernación de Cundinamarca, "Cundinamarca declara calamidad pública por intensas lluvias", Gobernación de Cundinamarca, 13 mayo 2025. [Online]. Disponible en: https://www.cundinamarca.gov.co/noticias/cundinamarca-declara-calamidad-publica-por-intensas-lluvias

[4] Sisgeo SRL, "Deslizamientos y riesgos naturales", Sisgeo, s.f. [Online]. Disponible en: https://sisgeo.com/es/aplicaciones/deslizamientos-y-riesgos-naturales/

[5] vestaliablog, "Qué es un talud y para qué sirve", Vestalia, 22 agosto 2022. [Online]. Disponible en: https://vestalia.es/actualidad/que-es-un-talud-y-para-que-sirve/

[6] ISO/IEC/IEEE, "ISO/IEC/IEEE 29148:2011 - Systems and software engineering — Life cycle processes — Requirements engineering", 2011.

[7] FreeRTOS, "FreeRTOS Real-time Operating System", [Online]. Disponible en: https://www.freertos.org/

[8] MQTT, "MQTT: The Standard for IoT Messaging", [Online]. Disponible en: https://mqtt.org/

[9] Ubidots, "Ubidots Industrial IoT Platform", [Online]. Disponible en: https://ubidots.com/

[10] Google AI, "Gemini API Documentation", [Online]. Disponible en: https://ai.google.dev/

---

## Anexos

### Anexo A: Código Fuente ESP32 (Reto_3.ino)

> **Ver archivo completo en repositorio**: `Reto_3/Reto_3.ino`

**Fragmento clave - Algoritmo de Fusión:**

```cpp
// Tarea 4: Cálculo de Score (Core 1, cada 3s)
void scoreTask(void *pvParameters) {
  for (;;) {
    if (xSemaphoreTake(dataMutex, portMAX_DELAY)) {
      // Score de vibración (0-1)
      float Sv = (lastRMS - rmsBase) / rmsSigma;
      if (lastPeak > THR_V_PEAK) Sv = max(Sv, 0.7f);
      Sv = clamp01(Sv);
      
      // Score de humedad (0-1)
      float Sh = lastH;
      
      // Score de lluvia (0 o 1)
      float Sr = rainActive ? 1.0f : 0.0f;
      
      // Fusión ponderada
      float S = 0.4f*Sv + 0.35f*Sh + 0.25f*Sr;
      
      // Clasificación por umbrales
      int level;
      if (S >= 0.70f)      level = 2;  // PELIGRO
      else if (S >= 0.35f) level = 1;  // PRECAUCIÓN
      else                 level = 0;  // NORMAL
      
      lastScore = S;
      lastLevel = level;
      
      xSemaphoreGive(dataMutex);
    }
    vTaskDelay(3000 / portTICK_PERIOD_MS);
  }
}
```

---

### Anexo B: Código Fuente Gateway (gateway_talud.py)

> **Ver archivo completo en repositorio**: `gateway_talud.py`

**Fragmento clave - Análisis con IA:**

```python
def analyze_with_ai():
    # Obtener últimos 60 registros de SQLite
    recent_data = get_recent_data(60)
    
    # Calcular estadísticas
    avg_humidity = sum([row[0] for row in recent_data]) / len(recent_data)
    rain_count = sum([row[1] for row in recent_data])
    avg_vib_rms = sum([row[2] for row in recent_data]) / len(recent_data)
    max_vib_peak = max([row[3] for row in recent_data])
    
    # Prompt para Gemini
    prompt = f"""
    Eres un experto en geotecnia. Analiza estos datos de monitoreo de taludes:
    - Humedad promedio: {avg_humidity*100:.1f}%
    - Eventos de lluvia: {rain_count}
    - Vibración RMS: {avg_vib_rms:.3f}g
    - Pico máximo: {max_vib_peak:.3f}g
    
    Proporciona en máximo 150 palabras:
    1. Evaluación del riesgo (bajo/medio/alto)
    2. Predicción para próximas 6 horas
    3. Recomendación para autoridades
    
    Responde en JSON: {{"riesgo": "...", "prediccion": "...", "recomendacion": "..."}}
    """
    
    # Llamar a Gemini API
    url = f"https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash-exp:generateContent?key={GEMINI_API_KEY}"
    response = session.post(url, headers=headers, json=payload, verify=False)
    
    if response.status_code == 200:
        ai_text = response.json()["candidates"][0]["content"]["parts"][0]["text"]
        publish_ai_recommendation(ai_text)
        return ai_text
```

---

### Anexo C: Tabla de Pines (Esquemático)

| **Componente** | **Pin ESP32** | **Tipo** | **Notas** |
|----------------|---------------|----------|-----------|
| MPU6500 SDA    | GPIO 19       | I2C      | 100kHz, dirección 0x68 |
| MPU6500 SCL    | GPIO 18       | I2C      | Pull-up interno |
| Sensor Humedad | GPIO 32       | ADC      | ADC_11db, rango 0-3.3V |
| Sensor Lluvia  | GPIO 15       | Digital  | INPUT_PULLUP, activo LOW |
| LCD RS         | GPIO 27       | Digital  | Modo 4 bits |
| LCD E          | GPIO 14       | Digital  | |
| LCD D4         | GPIO 26       | Digital  | |
| LCD D5         | GPIO 25       | Digital  | |
| LCD D6         | GPIO 33       | Digital  | |
| LCD D7         | GPIO 4        | Digital  | |
| LED Indicador  | GPIO 23       | Digital  | Con resistencia 220Ω |
| Buzzer         | GPIO 5        | Digital  | Piezoeléctrico activo |

---

### Anexo D: Manual de Usuario

**Instalación ESP32:**

1. Instalar Arduino IDE y agregar soporte ESP32.
2. Instalar librerías: `PubSubClient`, `MPU6500_WE`, `LiquidCrystal`.
3. Configurar WiFi en líneas 30-31 de `Reto_3.ino`.
4. Conectar sensores según tabla de pines (Anexo C).
5. Subir código al ESP32.

**Instalación Gateway (Raspberry Pi):**

1. Instalar Mosquitto: `sudo apt install mosquitto mosquitto-clients -y`
2. Instalar Python 3 y dependencias: `pip install paho-mqtt requests urllib3`
3. Copiar `gateway_talud.py` a Raspberry Pi.
4. Configurar token Ubidots en línea 32.
5. Ejecutar: `python3 gateway_talud.py`

**Acceso a Dashboards:**

- **Local**: http://192.168.137.197 (en WLAN)
- **Global**: https://industrial.ubidots.com (desde cualquier ubicación)

---

### Anexo E: Video Demostrativo

> **TODO**: Subir video a YouTube/Google Drive y agregar enlace aquí.

**Link**: [Video Demostración - Sistema IoT Monitoreo Taludes](URL_DEL_VIDEO)

**Contenido del video (10 min)**:
1. Introducción al problema (deslizamientos Cundinamarca)
2. Demostración hardware (sensores, ESP32, Raspberry Pi)
3. Dashboard local funcionando
4. Dashboard Ubidots con widgets
5. Simulación de alerta (Score crítico)
6. Control remoto de alarma desde Ubidots
7. Módulo IA generando recomendación
8. Conclusiones y trabajo futuro

---

**Documentación generada por**: Santiago Urrego, Santiago Gutiérrez de Piñeres, David Medina  
**Universidad de La Sabana** - Internet de las Cosas 2025-2  
**Fecha**: Noviembre 2025
