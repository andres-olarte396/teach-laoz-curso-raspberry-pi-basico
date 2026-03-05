# Módulo 0: Conceptos Previos Esenciales

Antes de conectar tu Raspberry Pi, asegúrate de entender estos conceptos básicos.

## 1. ¿Qué es un Sistema Operativo (SO)?

Imagina que el hardware (la placa verde) es un coche. El Sistema Operativo es el conductor. Sin conductor, el coche no se mueve.

- **Windows / MacOS:** Son SOs comerciales y cerrados.
- **Linux:** Es un SO de código abierto. Raspberry Pi OS está basado en **Linux**. Es muy potente y transparente, pero requiere aprender a "pedirle las cosas" con precisión.

## 2. Voltaje y Corriente: La Analogía del Agua

Para no quemar tu Raspberry Pi, entiende esto:

- **Voltaje (V):** Es la presión del agua. (3.3V o 5V).
- **Corriente (Amperios/mA):** Es la cantidad de agua que fluye.
- **Resistencia (Ohmios Ω):** Es como estrechar la tubería.

### Diagrama: Analogía del Agua

```mermaid
graph LR
    Tank[Tanque de Agua - Batería] -- Presión (Voltaje) --> Pipe[Tubería]
    Pipe -- Caudal (Corriente) --> Wheel[Rueda de Molino - LED]
    Pipe -- Estrechamiento --> Resistencia[Resistencia]
    Resistencia --> Wheel
```

> [!IMPORTANT]
> Los pines GPIO funcionan a **3.3V**. Si les metes **5V** (presión excesiva), reventarás la tubería (quemarás el chip).

## 3. Lógica Digital: 1 y 0

Los ordenadores solo entienden dos estados:

- **1 (HIGH / TRUE / ON):** Hay voltaje (3.3V).
- **0 (LOW / FALSE / OFF):** No hay voltaje (0V / GND).

Cuando programamos `led.on()`, estamos poniendo un **1** en ese pin.

### Estados Lógicos

```mermaid
stateDiagram-v2
    [*] --> Off
    Off --> On : led.on() / 3.3V / "1"
    On --> Off : led.off() / 0V / "0"
```

## 4. El Terminal vs Interfaz Gráfica

- **GUI (Interfaz Gráfica):** Ventanas, iconos, ratón. Fácil de usar, consume muchos recursos.
- **CLI (Línea de Comandos):** Texto puro. Difícil de aprender, pero extremadamente rápido y poderoso. En este curso perderemos el miedo a la pantalla negra.

## Recursos Adicionales

- **[Simulador Interactivo: Lógica Digital](simulacion_mod0_logica.html)** - ¡Prueba los estados 0 y 1!
- [Hardware de Raspberry Pi](documents/9.%20Raspberry%20Pi%20computer%20hardware%20-%20Raspberry%20Pi%20Documentation.pdf)
- [Procesadores](documents/12.%20Processors%20-%20Raspberry%20Pi%20Documentation.pdf)

---

**¿Listo?** Si entiendes que NO debes conectar 5V a un pin de 3.3V, ya estás listo para el Módulo 1.
