# Examen final de Seguridad de Redes · SNMPv2c y SNMPv3

**Video de la práctica:** enlace pendiente de publicación.

**Adrian Magallanes Feliz · Matrícula 2025-2139 · ITLA**

Laboratorio aislado en GNS3 con un router Cisco c7200, un switch, Ubuntu como estación administrativa y Kali como estación de prueba. La práctica documenta una modificación de `sysName.0` mediante SNMPv2c, la exposición de una comunidad de prueba en Wireshark y la migración a SNMPv3 con autenticación, cifrado y una ACL.

## Propósito

Demostrar cómo SNMPv2c expone la comunidad en texto claro y verificar cómo SNMPv3 protege el contenido de las consultas y limita el acceso administrativo.

## Topología y direccionamiento

```mermaid
flowchart TD
  R["R1 · Cisco c7200"] ---|"Fa0/0 ↔ Gi0/0"| S["Switch · VLAN 1"]
  S ---|"Gi0/1 ↔ ens33"| U["Ubuntu · Administrador"]
  S ---|"Gi0/2 ↔ eth0"| K["Kali · Estación de prueba"]
```

La red `10.21.39.0/24` se deriva del 21 y el 39 de la matrícula. Los equipos se conectan a la VLAN 1.

| Equipo | Interfaz IP | Dirección | Puerto del switch |
| --- | --- | --- | --- |
| Cisco c7200 · R1-ADRIAN-2139 | Fa0/0 | `10.21.39.1/24` | Gi0/0 |
| SW-ADRIAN-2139 | Vlan1 | `10.21.39.2/24` | — |
| Ubuntu Desktop · administrador | ens33 | `10.21.39.10/24` | Gi0/1 |
| Kali Linux · estación de prueba | eth0 | `10.21.39.20/24` | Gi0/2 |

## Evidencia en Wireshark

La captura se realizó en el enlace entre `Fa0/0` de R1 y `Gi0/0` del switch. Los números corresponden a la captura original.

| Paquete | Evidencia |
| --- | --- |
| 87 | Consulta de lectura SNMPv2c desde Ubuntu. El campo de comunidad aparece en texto claro. |
| 15814 y 15815 | Solicitud de escritura de `sysName.0` desde Kali y respuesta de R1. En la respuesta se leen la comunidad de prueba y el valor `HACKEADO-2139-OTRAVEZ`. |
| 2425 | Respuesta SNMPv3 de R1 a Ubuntu con el campo `encryptedPDU`. |

### Antes, ataque y después

Las imágenes reconstruyen los campos observados en Wireshark a partir de la evidencia del laboratorio.

**Antes · Consulta de lectura por SNMPv2c**

![Reconstrucción del paquete 87](imagenes/01-antes.svg)

**Ataque · Modificación del nombre del router**

La prueba desde Kali modificó el objeto `sysName.0`. La respuesta de R1 devolvió el valor de prueba. La comunidad y el contenido se podían leer en el tráfico SNMPv2c.

![Reconstrucción de la solicitud de escritura y su respuesta](imagenes/02-ataque.svg)

**Después · Respuesta protegida por SNMPv3**

![Reconstrucción del paquete 2425 con encryptedPDU](imagenes/03-despues.svg)

## Mitigación

- Retirada de las comunidades temporales de SNMPv2c y restauración del hostname `R1-ADRIAN-2139`.
- SNMPv3 en modo `authPriv`, con autenticación SHA y cifrado AES-128 para el usuario administrativo.
- Grupo `GRUPO-ADMIN` con acceso de lectura al árbol `system` mediante `VISTA-SISTEMA`.
- ACL estándar `SNMP-ADMIN-LAB` aplicada al grupo. La IP autorizada es `10.21.39.10`.

### Verificación en Cisco IOS

```cisco
show running-config | include ^hostname
show ip interface brief
show running-config | include ^snmp-server community
show snmp user
show snmp group
show access-lists SNMP-ADMIN-LAB
```

## Resultados

| Prueba | Resultado observado |
| --- | --- |
| Ping desde Ubuntu y Kali a R1 | 4 de 4 respuestas desde cada estación. |
| Consulta SNMPv2c desde Ubuntu tras retirar la comunidad de lectura | La consulta expiró. |
| Consulta SNMPv3 desde Ubuntu | R1 devolvió `R1-ADRIAN-2139`. |
| Consulta SNMPv3 de lectura desde Kali | La consulta expiró, con conectividad IP comprobada por ping. |

**Herramientas:** GNS3, Cisco IOS, Ubuntu Desktop, Kali Linux, Net-SNMP y Wireshark.

## Archivos del laboratorio

- [Configuración documentada de R1](configuraciones/R1-ADRIAN-2139.cfg)
- [Configuración documentada del switch](configuraciones/SW-ADRIAN-2139.cfg)
- [Imágenes de evidencia](imagenes/)

Las configuraciones recogen los ajustes de la práctica. El archivo de R1 usa marcadores para las claves SNMPv3. Las verificaciones se ejecutaron manualmente desde las consolas.
