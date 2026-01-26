![Header Módulo](header.svg)

# Módulo 6: Redes y Conectividad en Raspberry Pi

> **Fuentes transmutadas y ampliadas:** > `documents/6. Remote access` > `tutorials/Host a Wi-Fi hotspot with a Raspberry Pi`

---

## 6.1 Fundamentos de red (sin esto no hay servidor)

Una Raspberry Pi conectada a red **no es automáticamente accesible**.
Para que un servicio sea confiable, la red debe ser **predecible**.

### Conceptos mínimos obligatorios

- **IP:** Identificador del dispositivo en la red
  Ej: `192.168.1.50`
- **Gateway:** Ruta de salida hacia otras redes
- **DNS:** Traduce nombres a IP
- **Puerto:** Servicio específico dentro de una IP

> **Error común**
> “Funciona hoy, mañana no”.
> Casi siempre es un problema de **IP dinámica**.

---

## 6.2 Direccionamiento: IP dinámica vs estática

### Opción recomendada: IP reservada en el router

- El router asigna siempre la misma IP a la Pi
- Más simple
- Menos riesgo de errores

### Opción alternativa: IP estática en la Pi

Configuración en `/etc/dhcpcd.conf`:

```ini
interface wlan0
static ip_address=192.168.1.50/24
static routers=192.168.1.1
static domain_name_servers=192.168.1.1
```

> **Advertencia técnica**
> Una IP mal configurada **deja la Pi fuera de la red**.
> Documenta antes de tocar.

---

## 6.3 Diagnóstico básico de red (habilidad obligatoria)

Antes de “reiniciar todo”, verifica:

```bash
ip a
ip route
ping 8.8.8.8
ping google.com
```

Interpretación:

- Si `ping 8.8.8.8` falla → problema de red
- Si IP funciona pero DNS no → problema de resolución de nombres

> **Ingeniería básica**
> Diagnosticar primero, actuar después.

---

## 6.4 Acceso remoto avanzado

### SSH (control del sistema)

```bash
ssh usuario@ip
```

Buenas prácticas:

- Usar claves SSH
- Deshabilitar login por contraseña en sistemas críticos
- No exponer SSH a Internet

---

### Transferencia de archivos segura

#### SCP (línea de comandos)

```bash
scp archivo.txt usuario@ip:/home/usuario/
```

#### SFTP (clientes gráficos)

- FileZilla
- WinSCP

> **Regla profesional**
> Nunca copies archivos críticos “a mano” por USB si puedes hacerlo por red.

---

## 6.5 Raspberry Pi como punto de acceso WiFi (Hotspot)

En escenarios de campo (robots, kioskos, instalaciones remotas), **no siempre hay router**.

👉 La Raspberry Pi puede actuar como **AP independiente**.

### Componentes clave

- `hostapd` → punto de acceso
- `dnsmasq` → DHCP + DNS

Arquitectura básica:

```
Cliente WiFi
      ↓
Raspberry Pi (AP + DHCP)
      ↓
Servicios locales
```

---

### Casos de uso reales

- Robots controlados por navegador
- Sistemas portátiles
- Instalaciones temporales
- Laboratorios sin infraestructura

> **Advertencia de diseño**
> Un hotspot **no es Internet**.
> Es una red cerrada para control local.

---

## 6.6 Limitaciones y riesgos del modo hotspot

- Alcance limitado
- Interferencias
- Seguridad básica si no se configura bien
- Mayor consumo de CPU y energía

> **Error común**
> Usar hotspot como solución permanente.
> No escala, no es estable a largo plazo.

---

## 6.7 Buenas prácticas de red (mínimo profesional)

- Documentar IP, puertos y servicios
- No cambiar red “porque sí”
- Probar reconexión tras reinicio
- Verificar acceso remoto antes de desplegar
- Separar red de control y red de usuarios si es posible

---

## Resultado esperado del módulo

Al finalizar este módulo, el estudiante debe ser capaz de:

- Comprender cómo funciona una red IP básica
- Configurar acceso estable a la Raspberry Pi
- Diagnosticar problemas de conectividad
- Transferir archivos de forma segura
- Crear redes autónomas para proyectos de campo
- Identificar cuándo una solución de red **no es adecuada**

---

## Relación con el siguiente módulo

Este módulo es la base directa para:

- seguridad
- exposición de servicios
- IoT
- despliegues reales

> Un sistema que no es accesible de forma confiable
> **no es un sistema**.

---

Siguiente paso lógico:

- **Módulo 7: Seguridad Básica y Hardening**, o
- integrar **red + Flask + sensores** en un mini–proyecto, o
- diseñar **escenarios de fallo** (IP cambia, red cae, hotspot se reinicia).

Tú decides cómo subimos el siguiente escalón.

---

**Recursos Adicionales:**

- [Acceso Remoto](../documents/6.%20Remote%20access%20-%20Raspberry%20Pi%20Documentation.pdf)
- [Crear Hotspot WiFi](../tutorials/Host%20a%20Wi-Fi%20hotspot%20with%20a%20Raspberry%20Pi%20-%20Raspberry%20Pi.pdf)

## Diagramas Conceptuales

### Topología de Red

```mermaid
graph TD
    Router[Router Domestico] -->|IP 192.168.1.1| Switch
    subgraph Red_Local
        Switch -->|IP .50| Pi[Raspberry Pi]
        Switch -->|IP .51| PC[Tu Computador]
        PC -.->|SSH Port 22| Pi
    end
    Internet --> Router
```
