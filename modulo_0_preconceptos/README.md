![Header Módulo](header.svg)

# Módulo 0: Conceptos Previos (Nivelación)

> **Agente:** 12 (Analista de Preconceptos)

Antes de empezar, asegurémonos de hablar el mismo idioma.

## 0.1 Voltaje, Corriente y Resistencia

La triada sagrada de la electrónica para no quemar tu Pi.

- **Voltaje (V):** Presión del agua. La Pi usa 5V (USB) y 3.3V (GPIO).
- **Corriente (I):** Caudal de agua.
- **Resistencia (R):** El grifo que limita el caudal. **Siempre usa resistencias con LEDs.**

## 0.2 ¿Qué es una imagen de disco?

No es una foto. Es una copia exacta, bit a bit, de un disco duro o tarjeta SD. Cuando "quemamos" una imagen en la SD, estamos clonando un sistema operativo entero pre-configurado.

## 0.3 Cliente-Servidor

- **Servidor (Tu Raspberry Pi):** Espera peticiones y sirve datos (páginas web, archivos).
- **Cliente (Tu PC/Móvil):** Pide datos al servidor.

## 0.4 SSH (Secure Shell)

Es como manejar tu Raspberry Pi por control remoto, pero solo con texto. Es la herramienta más profesional y potente que aprenderás.

---

**Objetivo:** Perder el miedo a la terminal y entender por qué un cable rojo conectado donde no debe puede ser fatal.

## Diagramas Conceptuales

### Analogía Hidráulica (Voltaje, Corriente, Resistencia)

```mermaid
graph LR
    subgraph Analogía_Agua
        Tanque[Tanque - Voltaje] -->|Presión de Agua| Tubria[Tubería - Corriente]
        Tubria -->|Estrechamiento| Grifo[Grifo - Resistencia]
    end
    subgraph Electricidad
        V[Voltaje 5V/3.3V] -->|Fuerza| I[Corriente - Amperios]
        I -->|Limitador| R[Resistencia - Ohmios]
    end
    Analogía_Agua -.-> Electricidad
```
