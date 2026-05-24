# Controlador de dominio y DNS

## Objetivo

Configurar Windows Server como controlador de dominio principal del laboratorio y servidor DNS para el dominio `ortega-lab.local`.

Este documento cubre la preparación inicial del servidor, la instalación del rol Active Directory Domain Services, la promoción del servidor como controlador de dominio y la validación básica del servicio DNS.

## Datos utilizados

| Parámetro | Valor |
|---|---|
| Hostname | dc01 |
| Dominio | ortega-lab.local |
| Nombre NetBIOS | ORTEGALAB |
| IP | 192.168.10.50 |
| Máscara | 255.255.255.0 |
| Gateway | 192.168.10.2 |
| DNS preferido | 192.168.10.50 |

> Nota: no se configura un DNS público como DNS alternativo en el adaptador de red. En entornos Active Directory, los equipos del dominio deben consultar al DNS interno para localizar correctamente el controlador de dominio y los servicios asociados.

---

## Preparación inicial del servidor

Antes de instalar Active Directory, se configuró el servidor con un nombre identificable y una dirección IP fija.

El servidor fue nombrado como `dc01` y se configuró con la IP `192.168.10.50`, utilizando como gateway `192.168.10.2` y como DNS preferido su propia dirección IP.

Esta configuración es importante porque un controlador de dominio debe mantener una dirección estable dentro de la red.

## Validación inicial del servidor

Antes de instalar Active Directory, se validó el nombre del servidor y la configuración de red mediante comandos.

Comandos utilizados:

```cmd
hostname
ipconfig /all
```

La validación confirma que:

- El hostname del servidor es `dc01`.
- La dirección IPv4 configurada es `192.168.10.50`.
- La máscara de red es `255.255.255.0`.
- El gateway es `192.168.10.2`.
- El DNS preferido apunta al propio servidor: `192.168.10.50`.
- DHCP está deshabilitado en el adaptador, ya que se utiliza IP fija.

![Validación inicial de red en dc01](../screenshots/02-domain-controller-and-dns/01-dc01-initial-network-validation.png)

---

## Instalación del rol Active Directory Domain Services

Se instaló el rol **Active Directory Domain Services** desde Server Manager para preparar el servidor como controlador de dominio.

Ruta utilizada:

```text
Server Manager > Manage > Add Roles and Features
```

Rol seleccionado:

```text
Active Directory Domain Services
```

Durante la instalación, Windows Server añadió también las herramientas administrativas necesarias para gestionar Active Directory.

![Rol AD DS instalado](../screenshots/02-domain-controller-and-dns/02-ad-ds-role-installed.png)

---

## Promoción del servidor como controlador de dominio

Después de instalar el rol AD DS, se promocionó el servidor `dc01` como controlador de dominio de un nuevo bosque.

Configuración aplicada:

| Parámetro | Valor |
|---|---|
| Tipo de implementación | Nuevo bosque |
| Dominio raíz | ortega-lab.local |
| Nombre NetBIOS | ORTEGALAB |
| Servidor DNS | Sí |
| Catálogo global | Sí |

Durante este proceso se creó el dominio `ortega-lab.local` y el servidor quedó configurado como controlador de dominio principal del laboratorio.

El servidor fue reiniciado automáticamente al finalizar la promoción.

![Dominio creado en Active Directory](../screenshots/02-domain-controller-and-dns/03-domain-created.png)

---

## Validación de DNS

Al promocionar el servidor como controlador de dominio, se creó también la zona DNS correspondiente al dominio `ortega-lab.local`.

DNS es una pieza crítica en Active Directory, ya que permite que los equipos del dominio localicen controladores de dominio, servicios internos y registros necesarios para autenticación y aplicación de políticas.

En esta validación se comprobó la existencia de la zona DNS del dominio dentro de DNS Manager.

![Zona DNS del dominio](../screenshots/02-domain-controller-and-dns/04-dns-zone.png)

---

## Validaciones finales del controlador de dominio

Una vez promocionado el servidor, se realizaron validaciones básicas para comprobar el funcionamiento del controlador de dominio y DNS.

Comandos utilizados:

```cmd
hostname
ipconfig /all
dcdiag /q
nltest /dsgetdc:ortega-lab.local
nslookup ortega-lab.local
```

Validaciones esperadas:

- `hostname` debe devolver `dc01`.
- `ipconfig /all` debe mostrar la IP `192.168.10.50`.
- El DNS preferido debe seguir apuntando a `192.168.10.50`.
- `dcdiag /q` no debería mostrar errores críticos.
- `nltest` debe localizar correctamente el controlador de dominio.
- `nslookup` debe resolver el dominio `ortega-lab.local`.

![Validaciones finales del controlador de dominio](../screenshots/02-domain-controller-and-dns/05-dc01-final-validation.png)

---

## Resultado

El servidor `dc01` quedó configurado como controlador de dominio y servidor DNS del dominio `ortega-lab.local`.

Con esta base preparada, el siguiente paso será crear la estructura inicial de Active Directory: unidades organizativas, usuarios, grupos y posteriormente unir el cliente Windows al dominio.