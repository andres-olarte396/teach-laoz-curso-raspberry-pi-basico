# Módulo 5: Aplicaciones de Servidor y Multimedia

## 1. Introducción a Flask (Servidor Web)

Flask es un "micro-framework" de Python que permite crear páginas web fácilmente. Convertiremos la Pi en un servidor web local.

### Instalación

```bash
pip3 install flask
```

### Tu primera Web (`app.py`)

```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def home():
    return "<h1>¡Hola desde mi Raspberry Pi!</h1><p>Esta web está servida desde mi casa.</p>"

@app.route('/estado')
def estado():
    return "<h2>Todo funcionando correctamente.</h2>"

if __name__ == '__main__':
    # host='0.0.0.0' hace que sea visible para otros PC en la red
    app.run(debug=True, host='0.0.0.0')
```

Para verla, abre el navegador de tu PC y escribe la IP de la Raspberry: `http://192.168.1.XX:5000`

## 2. Proyecto Final: Web de Monitorización

Vamos a unir el Sensor del Módulo 4 con Flask. La web mostrará la temperatura real.

```python
from flask import Flask, render_template_string
import board
import adafruit_dht

app = Flask(__name__)
# Ojo: inicializar el sensor fuera del bucle de la ruta puede dar errores si hay concurrencia,
# pero para este ejemplo básico sirve.
dhtDevice = adafruit_dht.DHT11(board.D4)

PLANTILLA_HTML = """
<!DOCTYPE html>
<html>
<head>
    <title>Clima Pi</title>
    <meta http-equiv="refresh" content="10"> <!-- Recarga cada 10s -->
    <style>
        body { font-family: Arial; text-align: center; margin-top: 50px; background-color: #f0f0f0; }
        .caja { background: white; padding: 20px; border-radius: 10px; display: inline-block; box-shadow: 0 0 10px rgba(0,0,0,0.1); }
        h1 { color: #C51A4A; }
        .valor { font-size: 3em; font-weight: bold; }
    </style>
</head>
<body>
    <div class="caja">
        <h1>Monitor Raspberry Pi</h1>
        <p>Temperatura Actual:</p>
        <div class="valor">{{ temp }} °C</div>
        <p>Humedad:</p>
        <div class="valor">{{ hum }} %</div>
    </div>
</body>
</html>
"""

@app.route('/')
def index():
    try:
        t = dhtDevice.temperature
        h = dhtDevice.humidity
        if t is None or h is None:
             return "Leyendo sensor... espera unos segundos y recarga."
    except RuntimeError:
        return "Error leyendo sensor. Recarga."

    return render_template_string(PLANTILLA_HTML, temp=t, hum=h)

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=80)
    # Port 80 requiere sudo para ejecutar: sudo python3 app.py
```

### Diagrama de Secuencia: Arquitectura Flask

```mermaid
sequenceDiagram
    participant Sensor as DHT11 Sensor
    participant Python as Script Python
    participant CSV as Archivo CSV
    participant Web as Servidor Flask
    participant User as Usuario

    loop Cada 5 minutos
        Python->>Sensor: Leer Temperatura/Humedad
        Sensor-->>Python: Datos (24ºC, 45%)
        Python->>CSV: Escribir fila (Fecha, Hora, 24, 45)
    end

    User->>Web: Solicitar página (GET /)
    Web->>Sensor: Leer datos actuales
    Sensor-->>Web: Datos (24.1ºC, 45%)
    Web-->>User: HTML con datos renderizados
```

## 3. Centros Multimedia (Bonus)

Si quieres usar la Pi para ver pelis en la tele:

- **LibreELEC:** Es un sistema operativo mínimo que solo arranca **Kodi**. Transforma tu Pi en un Smart TV super potente.
- **RetroPie:** Para emular consolas antiguas (SNES, Sega, Arcade).

Basta con usar el **Raspberry Pi Imager** y elegir "Media Player OS" o "Emulation and Games OS" en lugar de Raspberry Pi OS.

## Recursos Adicionales

- [Bloqueador de Anuncios (Pi-Hole)](tutorials/Block%20ads%20at%20home%20with%20Pi-hole%20-%20Raspberry%20Pi.pdf)
- [Crear un NAS](tutorials/How%20to%20build%20a%20Raspberry%20Pi%20NAS%20-%20Raspberry%20Pi.pdf)
- [Crear un Hotspot WiFi](tutorials/Host%20a%20Wi-Fi%20hotspot%20with%20a%20Raspberry%20Pi%20-%20Raspberry%20Pi.pdf)
- [Juegos Retro (RetroPie)](tutorials/How%20to%20play%20retro%20games%20on%20your%20Raspberry%20Pi%20with%20RetroPie%20-%20Raspberry%20Pi.pdf)
- [Cluster de Raspberry Pis](tutorials/How%20to%20build%20a%20Raspberry%20Pi%20cluster%20-%20Raspberry%20Pi.pdf)

---

**¡Felicidades!** Has completado el curso básico. Has pasado de no saber qué era esa placa verde a tener tu propio servidor web con sensores reales. El límite ahora es tu imaginación.
