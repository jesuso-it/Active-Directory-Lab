# Active Directory Lab

## Descripción

Laboratorio práctico de Active Directory, DNS y GPO en Windows Server.

Este laboratorio simula un entorno básico de infraestructura Windows donde una organización necesita centralizar la gestión de usuarios, equipos y políticas mediante Active Directory.

## Objetivos

- Instalar y configurar Windows Server como controlador de dominio.
- Crear un dominio de laboratorio con Active Directory.
- Configurar DNS para la resolución interna del dominio.
- Crear usuarios, grupos y unidades organizativas.
- Unir un cliente Windows al dominio.
- Aplicar y validar una GPO básica.
- Documentar el procedimiento y aprendizajes.

## Tecnologías utilizadas

- Windows Server
- Active Directory Domain Services
- DNS
- Group Policy
- Windows 10/11 Pro
- CMD / PowerShell

## Topología

![Topología del laboratorio](diagrams/topology.png)

## Documentación

- [Entorno del laboratorio](docs/01-environment.md)
- [Controlador de dominio y DNS](docs/02-domain-controller-and-dns.md)
- [Usuarios, grupos y unión del cliente al dominio](docs/03-users-groups-and-client-join.md)
- [Configuración de GPO](docs/04-gpo-configuration.md)
- [Lecciones aprendidas](docs/05-lessons-learned.md)

## Resultado esperado

Al finalizar el laboratorio se espera contar con:

- Un dominio funcional llamado `ortega-lab.local`.
- Un controlador de dominio `dc01`.
- DNS interno operativo.
- Un cliente Windows unido al dominio.
- Usuarios, grupos y unidades organizativas creadas.
- Una GPO básica aplicada y validada correctamente.
