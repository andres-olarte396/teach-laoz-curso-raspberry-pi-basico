![Header Módulo](header.svg)

# Módulo 7: Sistema Operativo y Optimización en Raspberry Pi

> **Fuentes transmutadas y ampliadas:** > `documents/12. Processors` > `documents/16. SSDs` > `documents/13. Software sources`

---

## 7.1 Arquitectura del procesador: implicaciones reales

Las Raspberry Pi utilizan procesadores **ARM**, diseñados para:

- bajo consumo
- integración
- eficiencia energética

Ejemplo:

- Raspberry Pi 4 → **Broadcom BCM2711 (ARM Cortex-A72)**

### Consecuencias técnicas directas

- ❌ No se ejecutan binarios **x86 / x64** (Windows, Intel)
- ✔️ Se requieren binarios **ARM / ARM64**
- ✔️ Muchos proyectos Open Source soportan ARM
- ⚠️ Algunos software propietarios no existen para ARM

> **Error común**
> “No funciona el programa” no es un bug.
> Muchas veces es **incompatibilidad de arquitectura**.

### 32-bit vs 64-bit (criterio técnico)

| Sistema | Cuándo usar                          |
| ------- | ------------------------------------ |
| 32-bit  | Máxima compatibilidad, bajo consumo  |
| 64-bit  | Pi 4/5 con ≥4GB RAM, cargas modernas |

👉 Optimizar **no siempre** significa “usar 64-bit”.

---

## 7.2 Almacenamiento: el cuello de botella oculto

Las tarjetas **microSD**:

- son lentas
- tienen ciclos de escritura limitados
- se corrompen bajo cargas constantes

### Uso de SSD por USB

Ventajas:

- mayor velocidad de lectura/escritura
- menor latencia
- mayor confiabilidad

Procedimiento recomendado:

1. SSD + adaptador USB 3.0 (chipset compatible)
2. Clonar sistema o instalar desde cero
3. Configurar arranque USB

```bash
sudo raspi-config
# Advanced Options → Boot Order
```

> **Criterio profesional**
> Si el sistema escribe constantemente (logs, DB, NAS),
> **SD ≠ opción válida**.

---

## 7.3 Arranque y servicios: qué corre realmente

Optimizar no es “cerrar cosas al azar”.

Primero, entender **qué se está ejecutando**.

```bash
systemctl list-units --type=service
```

Ejemplos de servicios comunes:

- `ssh`
- `cron`
- `networking`
- servicios gráficos

### Buenas prácticas

- Deshabilitar solo lo que **entiendes**
- No eliminar servicios del sistema
- Documentar cambios

> **Error grave**
> Deshabilitar servicios “porque no sé qué hacen”.
> Eso rompe sistemas.

---

## 7.4 Gestión de software: repositorios y confianza

Linux instala software desde **repositorios firmados**, no desde ejecutables web.

### `apt`: el estándar

- Descarga
- Verifica firmas
- Gestiona dependencias

Archivos clave:

- `/etc/apt/sources.list`
- `/etc/apt/sources.list.d/`

> **Advertencia de seguridad**
> Agregar repositorios externos **sin criterio**
> compromete la integridad del sistema.

### Buen criterio de instalación

- Preferir repositorios oficiales
- Evitar scripts “curl | bash”
- Leer antes de ejecutar

---

## 7.5 Monitorización de recursos (optimizar sin medir es inútil)

Antes de optimizar, **mide**.

### Herramientas esenciales

```bash
htop            # CPU y procesos
free -h         # Memoria RAM
df -h           # Uso de disco
vcgencmd measure_temp
```

Interpretación básica:

- CPU alta constante → problema de proceso
- RAM llena → swapping (lento)
- Alta temperatura → throttling automático

> **Regla de oro**
> Si no sabes qué métrica mejora,
> **no estás optimizando**.

---

## 7.6 Temperatura y throttling

La Raspberry Pi **reduce frecuencia automáticamente** si se calienta.

Consecuencias:

- menor rendimiento
- comportamiento errático
- falsos “bugs”

Soluciones reales:

- disipador
- ventilación
- carcasa adecuada

> **Error común**
> Overclock sin control térmico.
> No es optimización, es desgaste.

---

## 7.7 Buenas prácticas de optimización

- Medir antes y después
- Cambiar **una variable a la vez**
- Documentar configuraciones
- Priorizar estabilidad sobre velocidad
- Optimizar solo cuando hay un problema real

---

## Resultado esperado del módulo

Al finalizar este módulo, el estudiante debe ser capaz de:

- Entender las limitaciones de la arquitectura ARM
- Elegir correctamente 32 vs 64 bits
- Mejorar rendimiento mediante almacenamiento adecuado
- Gestionar servicios sin romper el sistema
- Monitorizar recursos y detectar cuellos de botella
- Evitar “optimizaciones” peligrosas o inútiles

---

## Relación con el siguiente módulo

Este módulo prepara directamente para:

- seguridad
- despliegues estables
- sistemas que funcionan 24/7
- proyectos reales en producción

> Un sistema rápido pero inestable
> **no está optimizado**.

---

**Recursos Adicionales:**

- [Procesadores y Arquitectura](../documents/12.%20Processors%20-%20Raspberry%20Pi%20Documentation.pdf)
- [Guía de SSDs](../documents/16.%20SSDs%20-%20Raspberry%20Pi%20Documentation.pdf)
- [Fuentes de Software](../documents/13.%20Software%20sources%20-%20Raspberry%20Pi%20Documentation.pdf)

## Diagramas Conceptuales

### Cuello de Botella SD vs SSD

```mermaid
graph LR
    subgraph Bottleneck
        SD[Tarjeta SD] -->|~20MB/s| Bus[Bus SDIO]
    end
    subgraph High_Speed
        SSD[SSD SATA] -->|~300MB/s| USB3[Puerto USB 3.0]
    end
    Bus -.->|Lento| CPU
    USB3 ==>|Rapido| CPU
```
