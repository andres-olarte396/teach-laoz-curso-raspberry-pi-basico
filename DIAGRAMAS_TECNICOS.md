# Diagramas Técnicos: Curso Raspberry Pi (10 Módulos)

## Módulo 1: Ecosistema

```mermaid
graph TD
    Power[Fuente 5.1V USB-C] --> Pi
    SD[MicroSD 16GB+] --> Pi
    Pi --> HDMI[Monitor]
    Pi --> USB[Teclado/Mouse]
    Router --WiFi/Ethernet--> Pi
```

## Módulo 3: GPIO y LEDs

```mermaid
graph LR
    GPIO[GPIO Pin 3.3V] --> R[Resistencia]
    R --> LED
    LED --> GND
```

## Módulo 6: Redes (Hotspot vs Cliente)

```mermaid
graph TD
    subgraph Modo Cliente
    Router((Router WiFi)) --> Pi1[Raspberry Pi]
    Router --> PC[Tu PC]
    PC -.SSH.-> Pi1
    end

    subgraph Modo Hotspot
    Pi2[Raspberry Pi (Server)] --> Movil[Móvil]
    Pi2 --> Laptop
    end
```

## Módulo 9: Flujo IoT (Satélite/Impresora)

```mermaid
sequenceDiagram
    participant Sensor as Sensor/Radio
    participant Python as Script
    participant Net as Internet/Red
    participant User

    Sensor->>Python: Datos Crudos
    Python->>Python: Procesar/Decodificar
    Python->>Net: Enviar (MQTT/Web)
    Net->>User: Visualización
```
