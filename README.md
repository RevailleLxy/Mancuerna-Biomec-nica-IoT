# Mancuerna-Biomecanica-IoT
# Mancuerna Biomecánica IoT | Smart Training Dashboard

Sistema integral de monitoreo biomecánico en tiempo real diseñado para evaluar la calidad de ejecución en ejercicios de fuerza mediante telemetría inercial y análisis de fases de movimiento.

## Arquitectura del Sistema
1. **Adquisición de Datos (Edge / ESP32 + MPU6050):** Lectura de ángulo de inclinación, velocidad angular y aceleración lineal.
2. **Transporte Seguro (MQTT over TLS):** Publicación en tiempo real hacia HiveMQ Cloud bajo tópicos dinámicos (`mancuerna/+/datos`).
3. **Backend y Procesamiento Biomecánico (Python / Flask):**
   * Máquina de estados finitos (`ESPERA`, `SUBIENDO`, `ARRIBA`, `BAJANDO`) con calibración dinámica de rangos articulares.
   * Clasificación automática de repeticiones (`CORRECTA`, `RAPIDA`, `LENTA`) según tiempos ideales de fase concéntrica y excéntrica.
   * *Watchdog* concurrente para detección de desconexión de hardware y persistencia asíncrona en MySQL (Aiven Cloud).
4. **Visualización en Tiempo Real (Frontend):** Dashboard web responsivo construido con HTML5, Tailwind CSS y Chart.js para telemetría en vivo e historial de eficiencia.

## Stack Tecnológico
* **Backend:** Python 3, Flask, Paho-MQTT, MySQL Connector, Waitress / Gunicorn.
* **Frontend:** Tailwind CSS, JavaScript (Fetch API), Chart.js.
* **Infraestructura Cloud:** HiveMQ Cloud (MQTT TLS), Aiven (MySQL), Render.

## Instalación y Ejecución Local
1. Clonar el repositorio e instalar dependencias:
   ```bash
   pip install -r requirements.txt
