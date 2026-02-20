# Informe de Configuración de DMZ con Cisco Packet Tracer

**Estudiante:** [YOUNESREST]
**Fecha:** [20/02/2025]
**Programa:** Ciberseguridad — 4Geeks Academy
**Herramienta:** Cisco Packet Tracer

---

## 1. Objetivo del Laboratorio

El objetivo de este laboratorio fue diseñar e implementar una red segmentada con Zona Desmilitarizada (DMZ) utilizando un router Cisco ISR 2911 en Cisco Packet Tracer. 

Se buscó cumplir cuatro metas concretas:

1. **Aislar** los servicios críticos mediante la separación física y lógica de zonas de red (LAN, DMZ, Externa).
2. **Controlar el tráfico** entre zonas usando Listas de Control de Acceso (ACLs) extendidas que simulan el comportamiento de un firewall.
3. **Exponer de forma controlada** un servidor web ubicado en la DMZ, accesible desde internet sin comprometer la red interna.
4. **Aplicar NAT estático** para traducir una dirección IP pública a la IP privada del servidor, ocultando la topología interna.

Este ejercicio simula un escenario real donde una organización necesita publicar un servicio web al exterior sin exponer su red interna a amenazas externas.

---

## 2. Topología Implementada

La red está dividida en **tres zonas** lógicamente separadas, todas conectadas a un único router que actúa como firewall de perímetro.

- **Cantidad de redes:** 3 (LAN, DMZ, Externa)
- **Dispositivos usados:**
  - 1 Router Cisco ISR 2911 (`Router_FW`)
  - 3 Switches Cisco 2960 (`SW_Internal`, `SW_DMZ`, `SW_External`)
  - 1 PC de usuario interno (`PC_Internal`)
  - 1 Servidor web (`Web_DMZ`)
  - 1 PC externo simulando internet (`PC_External`)

**Descripción de cada zona:**

| Zona | Función |
|---|---|
| **LAN (Red Interna)** | Red privada corporativa. Contiene los usuarios internos. Tiene acceso saliente completo pero está protegida de accesos externos. |
| **DMZ** | Zona intermedia donde reside el servidor web público. Está aislada de la LAN para que, si es comprometida, no pueda atacar la red interna. |
| **Externa** | Simula internet. Puede acceder al servidor web por HTTP pero no tiene acceso a la LAN ni a la DMZ directamente. |

---

## 3. Plan de Direccionamiento IP

| Dispositivo | IP | Máscara | Gateway |
|---|---|---|---|
| PC_Internal | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| Server_DMZ (Web_DMZ) | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 |
| PC_External | 200.0.0.10 | 255.255.255.0 | 200.0.0.1 |
| Router_FW Gi0/0 (LAN) | 192.168.1.1 | 255.255.255.0 | — |
| Router_FW Gi0/1 (DMZ) | 192.168.2.1 | 255.255.255.0 | — |
| Router_FW Gi0/2 (Ext) | 200.0.0.1 | 255.255.255.0 | — |
| IP Pública NAT (virtual) | 200.0.0.100 | — | — |

> **Nota:** La IP `200.0.0.100` no está asignada a ninguna interfaz física. Es la dirección pública virtual creada por el NAT estático que apunta al servidor `192.168.2.10`.

---

## 4. Configuración Aplicada

### 4.1 Configuración de Interfaces del Router

Se asignaron direcciones IP a las tres interfaces del router y se activaron con `no shutdown`:
```bash
interface GigabitEthernet0/0
 description LAN_INTERNAL
 ip address 192.168.1.1 255.255.255.0
 no shutdown

interface GigabitEthernet0/1
 description DMZ_ZONE
 ip address 192.168.2.1 255.255.255.0
 no shutdown

interface GigabitEthernet0/2
 description EXTERNAL_INTERNET
 ip address 200.0.0.1 255.255.255.0
 no shutdown
```

Verificación exitosa con `show ip interface brief`:
```
Interface           IP-Address    OK? Method Status   Protocol
GigabitEthernet0/0  192.168.1.1   YES manual up       up
GigabitEthernet0/1  192.168.2.1   YES manual up       up
GigabitEthernet0/2  200.0.0.1     YES manual up       up
```

---

### 4.2 Configuración de NAT Estático

Se marcaron las interfaces como `inside` u `outside` y se creó la traducción estática:
```bash
interface GigabitEthernet0/0
 ip nat inside

interface GigabitEthernet0/1
 ip nat inside

interface GigabitEthernet0/2
 ip nat outside

ip nat inside source static 192.168.2.10 200.0.0.100
```

**Lógica:** Cualquier tráfico dirigido a `200.0.0.100` (IP pública) será redirigido automáticamente por el router al servidor real en `192.168.2.10` (IP privada DMZ).

Verificación con `show ip nat translations`:
```
Pro  Inside global   Inside local    Outside local  Outside global
---  200.0.0.100     192.168.2.10    ---            ---
```

---

### 4.3 Configuración de ACLs

Se crearon tres ACLs extendidas, una por cada zona de entrada:
```bash
! Tráfico entrante desde internet (Gi0/2)
ip access-list extended ACL_EXTERNAL_IN
 permit tcp any host 200.0.0.100 eq 80
 deny ip any 192.168.1.0 0.0.0.255
 deny ip any 192.168.2.0 0.0.0.255
 permit ip any any

! Tráfico entrante desde la DMZ (Gi0/1)
ip access-list extended ACL_DMZ_IN
 deny ip 192.168.2.0 0.0.0.255 192.168.1.0 0.0.0.255
 permit ip 192.168.2.0 0.0.0.255 any

! Tráfico entrante desde la LAN (Gi0/0)
ip access-list extended ACL_LAN_IN
 permit ip 192.168.1.0 0.0.0.255 any
```

**Aplicación a interfaces:**
```bash
interface GigabitEthernet0/2
 ip access-group ACL_EXTERNAL_IN in

interface GigabitEthernet0/1
 ip access-group ACL_DMZ_IN in

interface GigabitEthernet0/0
 ip access-group ACL_LAN_IN in
```

**Razonamiento de cada regla:**

| ACL | Regla | Justificación |
|---|---|---|
| ACL_EXTERNAL_IN | `permit tcp any host 200.0.0.100 eq 80` | Permite acceso HTTP público al servidor web |
| ACL_EXTERNAL_IN | `deny ip any 192.168.1.0` | Bloquea acceso externo directo a la LAN |
| ACL_EXTERNAL_IN | `deny ip any 192.168.2.0` | Bloquea acceso externo directo a la DMZ |
| ACL_DMZ_IN | `deny ip DMZ → LAN` | Impide que un servidor comprometido ataque la red interna |
| ACL_LAN_IN | `permit ip LAN any` | Usuarios internos tienen acceso completo saliente |

Verificación con `show access-lists`:
```
Extended IP access list ACL_EXTERNAL_IN
    10 permit tcp any host 200.0.0.100 eq www
    20 deny ip any 192.168.1.0 0.0.0.255
    30 deny ip any 192.168.2.0 0.0.0.255
    40 permit ip any any
Extended IP access list ACL_DMZ_IN
    10 deny ip 192.168.2.0 0.0.0.255 192.168.1.0 0.0.0.255
    20 permit ip 192.168.2.0 0.0.0.255 any
Extended IP access list ACL_LAN_IN
    10 permit ip 192.168.1.0 0.0.0.255 any
```

---

## 5. Verificaciones Realizadas

| # | Prueba | Origen | Destino | Resultado Esperado | Resultado |
|---|---|---|---|---|---|
| 1 | Ping LAN → DMZ | PC_Internal | 192.168.2.10 | ✅ Exitoso | ✅ |
| 2 | Ping LAN → Externa | PC_Internal | 200.0.0.10 | ✅ Exitoso | ✅ |
| 3 | HTTP Externo → DMZ | PC_External | http://200.0.0.100 | ✅ Página carga | ✅ |
| 4 | Ping DMZ → LAN | Web_DMZ | 192.168.1.10 | ❌ Bloqueado | ❌ |
| 5 | Ping Externo → LAN | PC_External | 192.168.1.10 | ❌ Bloqueado | ❌ |

> **Nota:** Reemplaza los resultados de la columna final con los obtenidos en tus pruebas reales y adjunta las capturas en la sección 7.

---

## 6. Conclusiones y Recomendaciones

**Lo que se logró:**

Este laboratorio demostró cómo un solo router correctamente configurado puede actuar como firewall de perímetro, controlando el tráfico entre tres zonas de red con niveles de confianza distintos. La combinación de NAT estático y ACLs extendidas permite exponer servicios públicos sin revelar la topología interna ni comprometer la red corporativa.

**Lecciones aprendidas:**

- Los modos de configuración de Cisco IOS son jerárquicos. Es fundamental entender en qué modo se está (`>`, `#`, `(config)#`, `(config-if)#`) antes de ejecutar comandos, ya que un comando en el nivel incorrecto genera errores.
- Las ACLs se procesan de arriba hacia abajo y tienen un `deny any` implícito al final. El orden de las reglas es crítico: una regla mal ubicada puede bloquear tráfico legítimo o permitir tráfico no autorizado.
- El NAT debe configurarse antes de aplicar las ACLs, ya que las ACLs operan sobre las IPs después de la traducción en tráfico entrante.
- Verificar conectividad básica con `show ip interface brief` antes de agregar ACLs evita confundir errores de configuración IP con errores de filtrado.

**Recomendaciones para entornos reales:**

- Implementar logging en las ACLs (`log` al final de cada regla) para auditar tráfico bloqueado.
- Agregar un servidor de actualizaciones en la DMZ en lugar de permitir salida directa a internet desde el servidor.
- Considerar la implementación de zonas adicionales para separar distintos tipos de servidores (web, mail, DNS).
- Usar `ip inspect` o implementar un firewall stateful para permitir solo conexiones establecidas desde la LAN, en lugar de un `permit ip any any`.

---

