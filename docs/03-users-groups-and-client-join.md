# Usuarios, grupos y unión del cliente al dominio

## Objetivo

Crear una estructura básica de Active Directory con unidades organizativas, usuarios y grupos, y unir el equipo `win-client-01` al dominio `ortega-lab.local`.

Este documento cubre una fase clave del laboratorio: pasar de tener un dominio creado a comenzar a administrarlo de forma práctica.

## Contexto técnico

Una vez configurado el controlador de dominio `dc01`, el siguiente paso es organizar Active Directory y validar que un cliente Windows puede integrarse correctamente al dominio.

En un entorno real, Active Directory no debería ser solo un contenedor donde se crean usuarios sin orden. Una estructura clara de unidades organizativas, grupos y equipos facilita la administración, la aplicación de políticas y el soporte técnico.

En esta fase del laboratorio se trabajó con:

- Unidades organizativas.
- Usuarios de prueba.
- Grupos de seguridad.
- Cliente Windows unido al dominio.
- Validaciones de conectividad, DNS y autenticación.

---

## Estructura de Active Directory

Se creó una estructura básica de unidades organizativas para separar usuarios, equipos y grupos.

Estructura propuesta:

```text
ortega-lab.local
│
├── OU=Usuarios
│   ├── OU=Administracion
│   ├── OU=Soporte
│   └── OU=Laboratorio
│
├── OU=Equipos
│   ├── OU=Clientes
│   └── OU=Servidores
│
└── OU=Grupos
```

Esta estructura permite organizar los objetos del dominio de forma más clara y facilita futuras configuraciones mediante GPO.

![Unidades organizativas creadas](../screenshots/03-users-groups-and-client-join/01-ous-created.png)

---

## Usuarios de prueba

Se crearon usuarios ficticios para simular diferentes perfiles dentro del dominio.

| Usuario | Área | Uso |
|---|---|---|
| ana.garcia | Administración | Usuario estándar |
| carlos.perez | Soporte | Usuario técnico |
| usuario.lab | Laboratorio | Usuario de prueba |

Estos usuarios permiten validar inicio de sesión, pertenencia a grupos y aplicación de políticas.

![Usuarios creados en Active Directory](../screenshots/03-users-groups-and-client-join/02-users-created.png)

---

## Grupos de seguridad

Se crearon grupos de seguridad para representar una administración más ordenada de permisos y futuras políticas.

| Grupo | Descripción |
|---|---|
| GG-Administracion | Grupo para usuarios administrativos |
| GG-Soporte-IT | Grupo para usuarios del área de soporte |
| GG-Laboratorio | Grupo para usuarios de laboratorio |

La gestión mediante grupos evita asignar permisos directamente a usuarios individuales y permite una administración más escalable.

![Grupos creados en Active Directory](../screenshots/03-users-groups-and-client-join/03-groups-created.png)

---

## Preparación del cliente Windows

Antes de unir `win-client-01` al dominio, se configuró su red para que utilizara como DNS principal el controlador de dominio `dc01`.

Configuración del cliente:

| Parámetro | Valor |
|---|---|
| Hostname | win-client-01 |
| IP | 192.168.10.51 |
| Máscara | 255.255.255.0 |
| Gateway | 192.168.10.2 |
| DNS preferido | 192.168.10.50 |
| DNS alternativo | Vacío |

> El DNS del cliente debe apuntar al controlador de dominio. Si el cliente usa un DNS público o el gateway como DNS, puede fallar la unión al dominio o la aplicación de políticas.

![Configuración de red del cliente](../screenshots/03-users-groups-and-client-join/04-client-network-config.png)

---

## Validación previa a la unión al dominio

Antes de unir el cliente al dominio, se validó conectividad y resolución DNS desde `win-client-01`.

Comandos utilizados:

```cmd
hostname
ipconfig /all
ping 192.168.10.50
ping dc01
nslookup ortega-lab.local
```

Validaciones esperadas:

- El hostname debe ser `win-client-01`.
- El cliente debe tener la IP `192.168.10.51`.
- El DNS preferido debe ser `192.168.10.50`.
- Debe existir conectividad con `dc01`.
- El nombre `dc01` debe resolver correctamente.
- El dominio `ortega-lab.local` debe resolver mediante DNS.

![Validación DNS y conectividad del cliente](../screenshots/03-users-groups-and-client-join/05-client-pre-domain-validation.png)

---

## Unión del cliente al dominio

Después de validar red y DNS, el equipo `win-client-01` fue unido al dominio:

```text
ortega-lab.local
```

Para realizar la unión se utilizaron credenciales con permisos para agregar equipos al dominio.

Después de completar el proceso, Windows solicitó reiniciar el equipo.

![Unión del cliente al dominio completada](../screenshots/03-users-groups-and-client-join/06-domain-join-success.png)

---

## Validación del equipo en Active Directory

Después del reinicio, se verificó que el equipo `win-client-01` apareciera dentro de Active Directory.

El equipo fue ubicado dentro de la unidad organizativa `Equipos > Clientes` para mantener una estructura ordenada.

![Cliente visible en Active Directory](../screenshots/03-users-groups-and-client-join/07-client-in-aduc.png)

---

## Inicio de sesión con usuario de dominio

Se validó el inicio de sesión en `win-client-01` utilizando un usuario del dominio.

Comandos utilizados para validar la sesión:

```cmd
whoami
echo %USERDOMAIN%
echo %USERDNSDOMAIN%
nltest /dsgetdc:ortega-lab.local
```

Validaciones esperadas:

- `whoami` debe mostrar un usuario del dominio.
- `%USERDOMAIN%` debe mostrar `ORTEGALAB`.
- `%USERDNSDOMAIN%` debe mostrar `ORTEGA-LAB.LOCAL`.
- `nltest` debe localizar correctamente el controlador de dominio.

![Inicio de sesión con usuario de dominio](../screenshots/03-users-groups-and-client-join/08-domain-user-login-validation.png)

---

## Resultado

Se creó una estructura básica de Active Directory con unidades organizativas, usuarios y grupos.

Además, el cliente `win-client-01` fue unido correctamente al dominio `ortega-lab.local` y se validó el inicio de sesión con un usuario de dominio.

Con esta fase completada, el laboratorio ya cuenta con una base funcional para aplicar políticas de grupo sobre usuarios o equipos del dominio.

## Conclusión técnica

La unión de un cliente al dominio depende directamente de una configuración correcta de red y DNS.

Aunque unir un equipo al dominio puede parecer una tarea sencilla, si el cliente no apunta al DNS interno correcto pueden aparecer errores de localización del dominio, autenticación o aplicación de GPO.

Por eso, antes de unir equipos al dominio, es importante validar conectividad, resolución DNS y configuración IP.