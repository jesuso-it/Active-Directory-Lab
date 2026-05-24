# Entorno del laboratorio

## Objetivo

Implementar un laboratorio básico de Active Directory para practicar la administración centralizada de usuarios, equipos y políticas en un entorno Windows Server.

## Escenario

Este laboratorio simula un entorno IT donde una organización necesita centralizar la gestión de usuarios y equipos mediante Active Directory, utilizar DNS para la resolución interna del dominio y aplicar configuraciones básicas mediante GPO.

## Alcance del laboratorio

El laboratorio incluye:

- Instalación y configuración de Windows Server como controlador de dominio.
- Creación de un dominio de laboratorio.
- Configuración de DNS.
- Creación de usuarios, grupos y unidades organizativas.
- Unión de un cliente Windows al dominio.
- Aplicación y validación de una GPO básica.

El servicio DHCP queda planteado como una ampliación posterior para evitar conflictos con otros servicios DHCP existentes en la red de pruebas.

## Datos del laboratorio

| Elemento | Valor |
|---|---|
| Dominio | ortega-lab.local |
| Nombre NetBIOS | ORTEGALAB |
| Controlador de dominio | dc01 |
| Cliente Windows | win-client-01 |
| Red | 192.168.10.0/24 |
| Gateway | 192.168.10.2 |
| IP del controlador de dominio | 192.168.10.50 |
| DNS principal | 192.168.10.50 |
| IP del cliente | 192.168.10.51 |

## Máquinas virtuales

| Hostname | Rol | Sistema operativo | Recursos |
|---|---|---|---|
| dc01 | Controlador de dominio / DNS | Windows Server 2022 Evaluation | 2 vCPU / 4 GB RAM / 80 GB |
| win-client-01 | Cliente unido al dominio | Windows 10/11 Pro | 2 vCPU / 4 GB RAM / 60 GB |

## Diseño de red

El laboratorio utiliza la red base `192.168.10.0/24`, asignando direcciones IP específicas para no interferir con otros hosts utilizados en laboratorios anteriores.

```text
Red: 192.168.10.0/24
Gateway: 192.168.10.2

dc01:
IP: 192.168.10.50
Rol: Controlador de dominio / DNS

win-client-01:
IP: 192.168.10.51
DNS: 192.168.10.50
Rol: Cliente Windows unido al dominio
```

### Máquinas virtuales creadas

La siguiente captura muestra las máquinas virtuales utilizadas en el laboratorio: `dc01` como servidor principal y `win-client-01` como cliente Windows.

![Máquinas virtuales creadas](../screenshots/01-environment/01-vms-created.png)

### Configuración de red del laboratorio

La siguiente captura muestra la configuración de red utilizada por las máquinas virtuales para asegurar que ambos equipos se encuentren en la misma red de laboratorio.01-environment

![Configuración de red del laboratorio](../screenshots/01-environment/02-lab-network-configuration.png)