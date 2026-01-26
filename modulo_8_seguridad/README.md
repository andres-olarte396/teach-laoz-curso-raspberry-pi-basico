![Header Módulo](header.svg)

# Módulo 8: Seguridad Básica y Hardening Inicial en Raspberry Pi

> **Fuentes transmutadas y ampliadas:** > `documents/3. Configuration` > `tutorials/Block ads at home with Pi-hole`

---

## 8.1 Principio fundamental de seguridad (antes de comandos)

> **Una Raspberry Pi conectada a red es un sistema expuesto.**
> No importa si es “solo para pruebas”.

Errores típicos:

- “Está en mi casa, no pasa nada”
- “Nadie va a atacarla”
- “Solo es una Pi”

👉 Todos esos sistemas **terminan siendo escaneados** si están en red.

La seguridad básica busca:

- reducir superficie de ataque
- evitar accesos triviales
- contener daños si algo falla

---

## 8.2 Usuarios y contraseñas: primer vector de ataque

Históricamente, Raspberry Pi usaba:

- usuario: `pi`
- contraseña: `raspberry`

Eso convirtió a miles de dispositivos en blancos automáticos.

### Buenas prácticas obligatorias

1. **Crear un usuario propio con privilegios controlados**
2. **Eliminar o deshabilitar usuarios genéricos**
3. **Usar contraseñas fuertes y únicas**

Ejemplo:

```bash
sudo adduser operador
sudo usermod -aG sudo operador
```

Luego:

```bash
sudo deluser pi
```

> **Principio de mínimo privilegio**
> Nadie debería usar `root` ni cuentas genéricas para trabajar.

---

## 8.3 Seguridad en SSH (más allá de “funciona”)

SSH es poderoso, pero también un objetivo común.

### Buenas prácticas mínimas

- Usar **claves SSH** en lugar de contraseñas
- Deshabilitar login por contraseña en sistemas estables
- No cambiar el puerto “por seguridad” (no es real)

Archivos clave:

- `/etc/ssh/sshd_config`

> **Error común**
> Pensar que cambiar el puerto SSH es seguridad.
> Eso solo reduce ruido, no ataques reales.

---

## 8.4 Pi-hole: seguridad, privacidad y visibilidad

Pi-hole no es solo “bloquear anuncios”.

### Qué hace realmente

- Actúa como **servidor DNS**
- Filtra dominios conocidos por:

  - publicidad
  - rastreo
  - malware

- Permite **ver qué dispositivos consultan qué dominios**

Arquitectura simplificada:

```plaintext
Dispositivo → Pi-hole → Internet
```

### Beneficios reales

- Reduce tráfico innecesario
- Mejora privacidad
- Detecta dispositivos sospechosos
- Introduce monitoreo de red básico

> **Valor educativo**
> Pi-hole enseña más sobre DNS y tráfico real
> que muchos cursos teóricos.

---

## 8.5 Firewall básico con UFW (control explícito)

Linux permite todo por defecto.
El firewall define **qué está permitido**, no qué se bloquea “a ciegas”.

### Configuración mínima responsable

```bash
sudo apt install ufw
sudo ufw allow ssh
sudo ufw enable
```

Verificar:

```bash
sudo ufw status
```

> ⚠️ **Advertencia crítica**
> Activar UFW sin permitir SSH
> **te deja fuera del sistema**.

---

## 8.6 Servicios en red: menos es más

Cada servicio abierto:

- escucha en un puerto
- consume recursos
- aumenta superficie de ataque

Buenas prácticas:

- Deshabilitar servicios no usados
- No instalar software “por probar”
- Documentar puertos abiertos

Comando útil:

```bash
ss -tuln
```

---

## 8.7 Backups y recuperación (seguridad también es resiliencia)

La seguridad no solo es evitar ataques, también **recuperarse**.

Buenas prácticas:

- Backup de configuración
- Imagen del sistema antes de cambios grandes
- Copia externa (no en la misma Pi)

> **Error común**
> “Luego hago backup”.
> Luego suele ser tarde.

---

## 8.8 Qué NO es este módulo

Este módulo **NO cubre**:

- hardening avanzado
- IDS / IPS
- cifrado de discos
- Zero Trust

👉 Eso pertenece a niveles avanzados o contextos corporativos.

---

## Resultado esperado del módulo

Al finalizar este módulo, el estudiante debe ser capaz de:

- Comprender riesgos reales al conectar una Pi a red
- Gestionar usuarios de forma segura
- Proteger accesos remotos básicos
- Aplicar un firewall funcional
- Entender el rol de Pi-hole en seguridad y privacidad
- Reducir superficie de ataque sin romper el sistema

---

## Relación con el siguiente módulo

Este módulo es clave para:

- IoT
- servicios expuestos
- despliegues permanentes
- proyectos integradores

> Un sistema que funciona pero es trivialmente vulnerable
> **no es un sistema aceptable**.

---

**Recursos Adicionales:**

- [Pi-Hole (Bloqueo de Anuncios)](../tutorials/Block%20ads%20at%20home%20with%20Pi-hole%20-%20Raspberry%20Pi.pdf)
- [Configuración de Usuarios](../documents/3.%20Configuration%20-%20Raspberry%20Pi%20Documentation.pdf)

## Diagramas Conceptuales

### Bloqueo con Pi-hole

```mermaid
sequenceDiagram
    participant PC
    participant Pi_Hole
    participant DNS_Google
    participant Ad_Server
    PC->>Pi_Hole: ¿Donde esta adserver.com?
    Pi_Hole->>Pi_Hole: Verificar Blacklist
    Pi_Hole-->>PC: 0.0.0.0 (Bloqueado)
    PC->>Pi_Hole: ¿Donde esta google.com?
    Pi_Hole->>DNS_Google: Resolver google.com
    DNS_Google-->>Pi_Hole: IP Real
    Pi_Hole-->>PC: IP Real
```
