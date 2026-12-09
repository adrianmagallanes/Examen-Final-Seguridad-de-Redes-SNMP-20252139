# Examen final de Seguridad de Redes · SNMPv2c y SNMPv3

**Adrian Magallanes Feliz · Matrícula 2025-2139 · ITLA**

Laboratorio aislado en GNS3 con un router Cisco c7200, un switch, Ubuntu como estación administrativa y Kali como estación de prueba. La práctica documenta una modificación de `sysName.0` mediante SNMPv2c, la exposición de una comunidad de prueba en Wireshark y la migración a SNMPv3 con autenticación, cifrado y una ACL.

## Topología y direccionamiento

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
