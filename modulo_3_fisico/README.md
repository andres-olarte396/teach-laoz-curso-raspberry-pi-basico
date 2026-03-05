![Header Módulo](header.svg)

# Módulo 3: Electrónica Básica y GPIO en Raspberry Pi

> **Fuente transmutada y ampliada:** > `documents/9. Raspberry Pi computer hardware` (Sección GPIO)

---

## 3.1 Conceptos eléctricos críticos (no negociables)

Antes de conectar cualquier componente, es obligatorio entender estos conceptos.
La Raspberry Pi **NO es tolerante a errores eléctricos**.

### Parámetros eléctricos clave

- **Voltaje lógico:**
  Los GPIO operan exclusivamente a **3.3V**.

- **Corriente máxima:**

  - ~**16 mA por pin**
  - ~**50 mA total** para todos los GPIO combinados

- **Tierra (GND):**
  Todos los circuitos deben compartir **referencia común**.

> [!DANGER] > **NUNCA** conectes 5V directamente a un pin GPIO.
> No hay protección interna.
> El daño es **instantáneo y permanente**.

> **Regla de diseño básico**
> Si un componente “funciona a 5V”, **NO se conecta directo** a GPIO.
> Se usa:
>
> - divisor resistivo
> - transistor
> - relé
> - optoacoplador

---

## 3.2 El Header GPIO: estructura y numeración

La Raspberry Pi expone un **header de 40 pines**, donde conviven:

- energía
- tierra
- señales digitales
- buses de comunicación

### Numeración correcta: BCM vs física

👉 En este curso se usa **numeración BCM**, que corresponde al controlador interno Broadcom.

**No mezclar numeraciones** es crítico.
Un error aquí puede:

- hacer que el circuito no funcione
- activar el pin incorrecto
- causar daños eléctricos

### Tipos de pines

- **Energía**

  - 5V → pines 2, 4
  - 3.3V → pines 1, 17

- **GND**

  - Pines 6, 9, 14, 20, 25, etc.

- **GPIO**

  - Pines programables (ej: GPIO17, GPIO2, etc.)

> **Buena práctica profesional**
> Consulta siempre un diagrama actualizado (`pinout`) antes de cablear.
> La memoria no es una fuente confiable.

---

## 3.3 Electrónica mínima para sobrevivir

### Componentes básicos

- **Resistencias:** limitan corriente
- **LEDs:** indicadores visuales
- **Botones:** entradas digitales
- **Protoboard:** pruebas sin soldar

> **Error común**
> Conectar un LED sin resistencia.
> Aunque “encienda”, estás **forzando el GPIO**.

---

## 3.4 Primer control físico: LED

Este ejercicio es equivalente al “Hello World” del hardware.

### Circuito correcto

1. **GPIO 17** → resistencia **330Ω**
2. Resistencia → ánodo del LED (+)
3. Cátodo del LED (–) → **GND**

> **Por qué 330Ω**
> Limita la corriente a un rango seguro (~5–8 mA),
> suficiente para ver el LED sin dañar el pin.

---

## 3.5 Librería `gpiozero`: abstracción bien hecha

`gpiozero` es una librería de alto nivel diseñada para:

- reducir errores comunes
- facilitar código legible
- fomentar programación orientada a eventos

👉 Es la **opción recomendada** para la mayoría de proyectos educativos y prototipos.

### Ejemplo: LED controlado por botón (evento, no bucle)

```python
from gpiozero import LED, Button
from signal import pause

led = LED(17)
boton = Button(2)

boton.when_pressed = led.on
boton.when_released = led.off

pause()
```

### Qué está pasando realmente

- GPIO17 → salida digital
- GPIO2 → entrada digital con resistencia pull-up interna
- No hay `while True`:
  el sistema reacciona a **eventos de hardware**

> **Ventaja técnica**
> Menor consumo de CPU
> Código más limpio
> Menos errores de temporización

---

## 3.6 GPIO no es magia: límites y responsabilidades

Cada GPIO:

- puede ser entrada o salida
- **no entrega potencia**
- no está diseñado para cargas reales

### Qué NO hacer

- Conectar motores directamente
- Alimentar relés sin módulo
- Conectar sensores de 5V sin adaptación
- “Probar a ver qué pasa”

> **Principio clave**
> GPIO controla señales,
> **no alimenta dispositivos**.

---

## 3.7 Buenas prácticas obligatorias en GPIO

- Revisar pinout antes de conectar
- Usar resistencias siempre
- Apagar la Pi antes de recablear
- Documentar conexiones (foto o esquema)
- Probar primero con multímetro si hay dudas

---

## Resultado esperado del módulo

Al finalizar este módulo, el estudiante debe ser capaz de:

- Comprender los límites eléctricos de la Raspberry Pi
- Identificar correctamente pines GPIO, energía y GND
- Construir circuitos simples de forma segura
- Controlar LEDs y botones desde Python
- Evitar errores comunes que dañan el hardware

---

## Relación con el siguiente módulo

Este módulo es la base directa para:

- sensores
- relés
- automatización
- proyectos IoT reales

> Sin respeto por la electrónica básica,
> **ningún proyecto con Raspberry Pi es confiable**.

---

**Recursos Adicionales:**

- [Hardware GPIO Ref](../documents/9.%20Raspberry%20Pi%20computer%20hardware%20-%20Raspberry%20Pi%20Documentation.pdf)
- [Inspiración: Reactor Arc](../tutorials/Raspberry%20Pi%20Pico%20Iron%20Man%20Arc%20Reactor%20-%20Raspberry%20Pi.pdf)


## Diagramas Conceptuales

### Circuito Seguro LED

```mermaid
graph LR
    GPIO[GPIO Pin 3.3V] -->|Corriente| R[Resistencia Limitadora]
    R -->|Ajustada| LED
    LED --> GND[Tierra Comun]
    style GPIO fill:#f9f,stroke:#333,stroke-width:2px
    style GND fill:#333,stroke:#fff,stroke-width:2px,color:#fff
```
