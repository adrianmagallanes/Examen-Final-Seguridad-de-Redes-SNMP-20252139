# Examen final de Seguridad de Redes · SNMPv2c y SNMPv3

**[Video de la práctica y demostraciones en vivo](https://youtu.be/935yCs64guw)**

El video muestra en vivo el ataque, desde el descubrimiento de la comunidad SNMPv2c hasta el cambio del nombre del router en la consola. También incluye la comprobación posterior a la mitigación, con la repetición del intento de escritura y la consulta exitosa de Ubuntu por SNMPv3.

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

### Direccionamiento y conectividad

![Nombre de R1 y estado de Fa0/0](imagenes/router-interfaz.png)

![Nombre del switch en la consola](imagenes/switch-hostname.png)

![Dirección de Ubuntu en ens33](imagenes/ubuntu-ip.png)

![Cuatro respuestas al ping desde Ubuntu](imagenes/ubuntu-ping.png)

![Direcciones de eth0 en Kali](imagenes/kali-eth0.png)

![Ping desde 10.21.39.20 al router](imagenes/kali-ping.png)

## Evidencia en Wireshark

La captura se realizó en el enlace entre `Fa0/0` de R1 y `Gi0/0` del switch. Los números corresponden a la captura original.

| Paquete | Evidencia |
| --- | --- |
| 87 | Consulta de lectura SNMPv2c desde Ubuntu. El campo de comunidad aparece en texto claro. |
| 15814 y 15815 | Solicitud de escritura de `sysName.0` desde Kali y respuesta de R1. En la respuesta se leen la comunidad de prueba y el valor `HACKEADO-2139-OTRAVEZ`. |
| 2425 | Respuesta SNMPv3 de R1 a Ubuntu con el campo `encryptedPDU`. |

### Antes, ataque y después

Las capturas originales muestran el tráfico antes y después de la mitigación. El esquema de la escritura resume los campos de la solicitud y su respuesta.

**Antes · Consulta de lectura por SNMPv2c**

![Comunidad de lectura visible en el paquete 87](imagenes/snmpv2c.png)

**Ataque · Modificación del nombre del router**

La prueba desde Kali modificó el objeto `sysName.0`. La respuesta de R1 devolvió el valor de prueba. La comunidad y el contenido se podían leer en el tráfico SNMPv2c.

La demostración completa del ataque y su efecto en el router se ven en el [video de la práctica](https://youtu.be/935yCs64guw).

![Reconstrucción de la solicitud de escritura y su respuesta](imagenes/02-ataque.svg)

**Después · Respuesta protegida por SNMPv3**

![Respuesta cifrada del paquete 2425](imagenes/snmpv3.png)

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

![Usuario adrian con SHA y AES-128](imagenes/usuario-snmpv3.png)

![Retirada de la comunidad y ACL del administrador](imagenes/acl.png)

![Guardado de la configuración con confirmación de IOS](imagenes/guardado.png)

## Resultados

| Prueba | Resultado observado |
| --- | --- |
| Ping desde Ubuntu y Kali a R1 | 4 de 4 respuestas desde cada estación. |
| Consulta SNMPv2c desde Ubuntu tras retirar la comunidad de lectura | La consulta expiró. |
| Consulta SNMPv3 desde Ubuntu | R1 devolvió `R1-ADRIAN-2139`. |
| Consulta SNMPv3 de lectura desde Kali | La consulta expiró, con conectividad IP comprobada por ping. |

![Consulta SNMPv2c tras retirar la comunidad](imagenes/timeout-v2c.png)

![Respuesta SNMPv3 al administrador](imagenes/consulta-v3.png)

![Tráfico SNMPv3 entre Kali y R1](imagenes/trafico-kali.png)

**Herramientas:** GNS3, Cisco IOS, Ubuntu Desktop, Kali Linux, Net-SNMP y Wireshark.

## Archivos del laboratorio

- [Configuración documentada de R1](configuraciones/R1-ADRIAN-2139.cfg)
- [Configuración documentada del switch](configuraciones/SW-ADRIAN-2139.cfg)
- [Imágenes de evidencia](imagenes/)

Los archivos `.cfg` reconstruyen la configuración final del laboratorio a partir de las evidencias y la topología documentada. Para aplicarlos, entra en `configure terminal` en cada equipo. En R1, sustituye los marcadores por tus claves SNMPv3 antes de pegar el bloque. Después de verificar la conectividad y SNMPv3, guarda con `copy running-config startup-config`.
