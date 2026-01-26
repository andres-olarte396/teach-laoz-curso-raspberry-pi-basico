# Diagramas Técnicos: Curso Raspberry Pi

## Módulo 0: Conceptos Previos

### Analogía del Agua (Voltaje y Corriente)

```mermaid
graph LR
    Tank[Tanque de Agua - Batería] -- Presión (Voltaje) --> Pipe[Tubería]
    Pipe -- Caudal (Corriente) --> Wheel[Rueda de Molino - LED]
    Pipe -- Estrechamiento --> Resistencia[Resistencia]
    Resistencia --> Wheel
```

### Lógica Digital

```mermaid
stateDiagram-v2
    [*] --> Off
    Off --> On : led.on() / 3.3V / "1"
    On --> Off : led.off() / 0V / "0"
```

## Módulo 1: Ecosistema y Configuración

### Diagrama de Conexiones Básico

```mermaid
graph TD
    Power[Fuente USB-C] -->|Alimentación| Pi(Raspberry Pi 4/5)
    SD[Tarjeta MicroSD] -->|SO y Datos| Pi
    Pi -->|MicroHDMI| Monitor
    Pi -->|USB| Teclado
    Pi -->|USB| Mouse
```

## Módulo 2: Estructura de Linux

### Árbol de Directorios (Ejemplo)

```mermaid
graph TD
    Root["/"] --> Bin[bin/]
    Root --> Home[home/]
    Home --> PiUser[pi/]
    PiUser --> Docs[Documents/]
    PiUser --> Projects[Proyectos/]
    Projects --> PyScript[script.py]
    Root --> Etc[etc/]
```

## Módulo 3: Flujo GPIO (LED)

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

## Módulo 4: Lógica de Control (Sensores)

```mermaid
flowchart TD
    Start[Inicio] --> Read{Leer Sensor};
    Read -->|Temp > 30ºC| FanON[Encender Ventilador];
    Read -->|Temp <= 30ºC| FanOFF[Apagar Ventilador];
    FanON --> Wait[Esperar 5 seg];
    FanOFF --> Wait;
    Wait --> Read;
```

## Módulo 5: Arquitectura Web Flask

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
