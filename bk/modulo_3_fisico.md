# Módulo 3: El Mundo Físico: GPIO y Electrónica Básica

## 1. El Header GPIO (General Purpose Input/Output)

Lo que hace especial a la Raspberry Pi son esos 40 pines metálicos en el borde. A través de ellos, podemos controlar el mundo real.

### Reglas de Oro

1. **Voltaje:** Los pines funcionan a **3.3V**. Conectar algo de 5V (como los de Arduino antiguos) puede destruir tu Pi.
2. **Corriente:** Suministran muy poca corriente (aprox 16mA). No conectes motores directamente; usa transistores o drivers.
3. **Numeración:**
   - **Physical:** Número físico del pin (1 al 40).
   - **BCM:** (Broadcom) Número funcional del chip (GPIO 17, GPIO 27, etc.). **Esta es la que usaremos en Python.**

## 2. Componentes Básicos

- **Protoboard:** Placa de pruebas para conectar cables sin soldar.
- **LED:** Diodo Emisor de Luz. Tiene polaridad (pata larga = positivo/ánodo).
- **Resistencia:** Imprescindible para no quemar el LED. Una de **330Ω** (naranja-naranja-marrón) es ideal.
- **Cables Jumper:** Macho-Hembra para conectar de la Pi a la protoboard.

## 3. "Hola Mundo" Físico: Parpadeo de un LED

Vamos a usar la librería moderna **`gpiozero`** que es mucho más fácil que la antigua `RPi.GPIO`.

### Circuito

1. Conecta el GND (Pin 6 de la Pi) a la línea azul (-) de la protoboard.
2. Conecta el GPIO 17 (Pin 11 físico) a una pata de la resistencia.
3. La otra pata de la resistencia al Ánodo (+) del LED.
4. El Cátodo (-) del LED a la línea azul (GND).

```mermaid
graph TD
    subgraph Raspberry Pi
    GPIO17[GPIO 17]
    GND[GND - Pin 6]
    end

    subgraph Protoboard
    Resistencia[Resistencia 330Ω]
    LED[LED Rojo]
    end

    GPIO17 -- Cable Jumper --> Resistencia
    Resistencia -- Pata Larga (+) --> LED
    LED -- Pata Corta (-) --> GND
```

### El Código (`led.py`)

```python
from gpiozero import LED
from time import sleep

# Configuramos el LED en el pin GPIO 17 (BCM)
rojo = LED(17)

while True:
    rojo.on()
    print("Encendido")
    sleep(1)

    rojo.off()
    print("Apagado")
    sleep(1)
```

## 4. Lectura de Entradas: Botón

Ahora queremos que la Pi reaccione cuando pulsamos un botón.

### Diagrama de Circuito (Botón)

Conecta un botón entre el **GPIO 2** y **GND**.

### El Código (`boton.py`)

```python
from gpiozero import Button

# GPIO 2 tiene una resistencia pull-up física, ideal para botones
boton = Button(2)

print("Esperando pulsación...")
boton.wait_for_press()
print("¡Botón pulsado!")
```

O, usando eventos para no congelar el programa:

```python
from gpiozero import Button, LED
from signal import pause

led = LED(17)
boton = Button(2)

def encender():
    led.on()
    print("Luz ON")

def apagar():
    led.off()
    print("Luz OFF")

boton.when_pressed = encender
boton.when_released = apagar

pause() # Mantiene el programa corriendo
```

## Recursos Adicionales

- **[Simulador GPIO (LED)](simulacion_gpio.html)** - Módulo 3.
- [Tutorial Inspiración: Reactor Arc (Pico)](tutorials/Raspberry%20Pi%20Pico%20Iron%20Man%20Arc%20Reactor%20-%20Raspberry%20Pi.pdf) - _Aunque es para Pico, la lógica de LEDs es similar._
- [Hardware Raspberry Pi (GPIO)](documents/9.%20Raspberry%20Pi%20computer%20hardware%20-%20Raspberry%20Pi%20Documentation.pdf)
