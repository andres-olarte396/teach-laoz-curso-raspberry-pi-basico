# Módulo 4: Aplicaciones Prácticas y Sensores

## 1. Sensores Digitales vs Analógicos

- **Digitales:** Envían "1" o "0", o trenes de pulsos de datos complejos (como el DHT11). Raspberry Pi los lee nativamente.
- **Analógicos:** Su voltaje varía (ej: 0V a 3.3V) según lo que miden (luz, humedad de suelo). **Raspberry Pi NO tiene pines analógicos.** Necesitas un conversor ADC (como el MCP3008) para leerlos, o usar sensores digitales.

## 2. Sensor de Temperatura y Humedad (DHT11/DHT22)

Son sensores muy comunes y baratos que envían señal digital.

### Conexión (DHT11)

Tiene 3 pines:

- **VCC (+):** A 3.3V (o 5V, depende del módulo).
- **GND (-):** A GND.
- **DATA / OUT:** A un GPIO (ej: GPIO 4).

> [!NOTE]
> Algunos módulos ya incluyen la resistencia pull-up necesaria. Si usas el sensor "pelado", pon una resistencia de 4.7kΩ o 10kΩ entre VCC y DATA.

### Código

Necesitamos una librería específica: `adafruit-circuitpython-dht`.

```bash
# Instalación en terminal
sudo apt-get update
sudo apt-get install libgpiod2
pip3 install adafruit-circuitpython-dht
```

```python
import time
import board
import adafruit_dht

# Inicializamos el dispositivo, usando el pin GPIO 4 (D4)
dhtDevice = adafruit_dht.DHT11(board.D4)

while True:
    try:
        # Imprimir valores
        temperatura = dhtDevice.temperature
        humedad = dhtDevice.humidity
        print(f"Temp: {temperatura} C    Humedad: {humedad}% ")

    except RuntimeError as error:
        # Los sensores DHT son lentos y a veces fallan la lectura.
        print(error.args[0])
        time.sleep(2.0)
        continue
    except Exception as error:
        dhtDevice.exit()
        raise error

    time.sleep(2.0)
```

## 3. Control de Potencia: Relés

Para controlar bombillas de 220V/110V con una Raspberry Pi (que funciona a 3.3V), usamos un **Relé**.

> [!CAUTION] > **PELIGRO DE ALTO VOLTAJE.** Si eres principiante, NO manipules cables de enchufe. Usa el relé para controlar dispositivos de bajo voltaje (12V) o usa un "enchufe inteligente" comercial compatible.

El módulo de relé se conecta igual que un LED: VCC, GND y una señal (IN) a un GPIO.

```python
from gpiozero import OutputDevice
from time import sleep

# Los relés a veces se activan con nivel BAJO (Low trigger)
rele = OutputDevice(21, active_high=False, initial_value=False)

rele.on() # Activa el relé (clic!)
sleep(1)
rele.off() # Apaga el relé
```

## 4. Proyecto: Mini Estación Meteorológica (Logger)

### Lógica de Control

```mermaid
flowchart TD
    Start[Inicio] --> Read{Leer Sensor};
    Read -->|Temp > 30ºC| FanON[Encender Ventilador];
    Read -->|Temp <= 30ºC| FanOFF[Apagar Ventilador];
    FanON --> Wait[Esperar 5 seg];
    FanOFF --> Wait;
    Wait --> Read;
```

Vamos a guardar los datos en un archivo CSV para analizarlos luego en Excel.

```python
import time
import board
import adafruit_dht
import csv
from datetime import datetime

dhtDevice = adafruit_dht.DHT22(board.D4)
archivo_log = "clima.csv"

# Crear cabecera si no existe
with open(archivo_log, "a") as f:
    f.write("Fecha,Hora,Temperatura,Humedad\n")

while True:
    try:
        t = dhtDevice.temperature
        h = dhtDevice.humidity
        ahora = datetime.now()

        reg_fecha = ahora.strftime("%Y-%m-%d")
        reg_hora = ahora.strftime("%H:%M:%S")

        print(f"Grabando: {reg_fecha} {reg_hora} -> T:{t} H:{h}")

        with open(archivo_log, "a") as f:
            f.write(f"{reg_fecha},{reg_hora},{t},{h}\n")

    except RuntimeError:
        print("Error de lectura, reintentando...")

    time.sleep(300) # Leer cada 5 minutos
```

## Recursos Adicionales

- **[Simulador de Termostato (Sensores)](simulacion_mod4_clima.html)** - Entiende la lógica condicional `if/else`.
- [Hardware de Cámara](documents/21.%20Camera%20-%20Raspberry%20Pi%20Documentation.pdf)
- [Software de Cámara](documents/7.%20Camera%20software%20-%20Raspberry%20Pi%20Documentation.pdf)
- [Cámara con IA](documents/22.%20AI%20Camera%20-%20Raspberry%20Pi%20Documentation.pdf)
- [Tutorial Avanzado: Satélite Meteorológico](tutorials/Build%20your%20own%20weather%20satellite%20receiving%20station%20-%20Raspberry%20Pi.pdf)
- [Tutorial: Webcam USB](tutorials/Plug-and-play%20Raspberry%20Pi%20USB%20webcam%20-%20Raspberry%20Pi.pdf)
