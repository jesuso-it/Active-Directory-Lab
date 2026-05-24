# Configuración de GPO

## Objetivo

Crear, aplicar y validar una política de grupo en el dominio `ortega-lab.local`.

En esta fase del laboratorio se configura una GPO sencilla y segura para mostrar un mensaje legal al iniciar sesión en el cliente `win-client-01`.

El objetivo no es aplicar una política compleja, sino validar que un equipo unido al dominio puede recibir configuraciones centralizadas desde Active Directory.

## Contexto técnico

Las Group Policy Objects permiten administrar configuraciones de usuarios y equipos dentro de un dominio Active Directory.

En entornos corporativos, las GPO se utilizan para aplicar configuraciones de seguridad, restricciones, scripts, mapeo de unidades, configuración de escritorio, políticas de contraseñas y muchos otros ajustes de forma centralizada.

Para este laboratorio se utiliza una GPO de equipo, aplicada sobre la OU donde se encuentra `win-client-01`.

---

## GPO implementada

Se creó una GPO para mostrar un mensaje legal al iniciar sesión en equipos del dominio.

| Parámetro | Valor |
|---|---|
| Nombre de la GPO | GPO-LAB-Mensaje-Inicio-Sesion |
| Tipo de configuración | Computer Configuration |
| OU vinculada | Equipos > Clientes |
| Equipo objetivo | win-client-01 |
| Dominio | ortega-lab.local |

---

## Creación de la GPO

La GPO fue creada desde **Group Policy Management** y vinculada a la OU `Clientes`, donde se encuentra el equipo `win-client-01`.

Ruta utilizada:

```text
Group Policy Management
> Forest: ortega-lab.local
> Domains
> ortega-lab.local
> Equipos
> Clientes
```

Nombre de la GPO:

```text
GPO-LAB-Mensaje-Inicio-Sesion
```

![GPO creada](../screenshots/04-gpo-configuration/01-gpo-created.png)

---

## Configuración aplicada

Se configuraron las opciones de mensaje legal al iniciar sesión desde la siguiente ruta:

```text
Computer Configuration
> Policies
> Windows Settings
> Security Settings
> Local Policies
> Security Options
```

Políticas configuradas:

```text
Interactive logon: Message title for users attempting to log on
Interactive logon: Message text for users attempting to log on
```

Título configurado:

```text
Entorno de laboratorio IT
```

Texto configurado:

```text
Este equipo forma parte del laboratorio Active Directory Lab. Acceso destinado a pruebas técnicas y validación de políticas de grupo.
```

![Configuración de la GPO](../screenshots/04-gpo-configuration/02-gpo-settings.png)

---

## Vinculación de la GPO

La GPO fue vinculada a la OU:

```text
Equipos > Clientes
```

Esta vinculación permite que la política se aplique a los equipos ubicados dentro de esa OU.

En este laboratorio, el equipo objetivo es:

```text
win-client-01
```

![GPO vinculada a la OU Clientes](../screenshots/04-gpo-configuration/03-gpo-linked-ou.png)

---

## Aplicación de la política en el cliente

En el equipo `win-client-01`, se forzó la actualización de políticas mediante el comando:

```cmd
gpupdate /force
```

Este comando permite solicitar al cliente que actualice las políticas de usuario y equipo recibidas desde el dominio.

![Ejecución de gpupdate force](../screenshots/04-gpo-configuration/04-gpupdate-force.png)

---

## Validación de aplicación de GPO

Después de actualizar las políticas, se validó la aplicación de la GPO con:

```cmd
gpresult /r /scope computer
```

La validación esperada es que la GPO `GPO-LAB-Mensaje-Inicio-Sesion` aparezca dentro de las políticas aplicadas al equipo.

![Validación de GPO aplicada](../screenshots/04-gpo-configuration/05-gpresult-validation.png)

---

## Resultado visual en el cliente

Después de cerrar sesión o reiniciar el cliente, se validó que el mensaje legal configurado aparece antes del inicio de sesión.

Esto confirma que la política fue aplicada correctamente sobre el equipo `win-client-01`.

![Resultado visual de la GPO](../screenshots/04-gpo-configuration/06-gpo-result.png)

---

## Resultado

La GPO `GPO-LAB-Mensaje-Inicio-Sesion` fue creada, vinculada y aplicada correctamente sobre el equipo `win-client-01`.

Con esta configuración se validó que el dominio `ortega-lab.local` puede aplicar políticas centralizadas sobre equipos unidos al dominio.

## Conclusión técnica

Las GPO son una herramienta fundamental para administrar configuraciones de forma centralizada en entornos Active Directory.

Aunque en este laboratorio se aplicó una política sencilla, el flujo utilizado representa una base importante:

1. Crear la GPO.
2. Configurar la política.
3. Vincularla a la OU correcta.
4. Forzar actualización en el cliente.
5. Validar con `gpresult`.
6. Comprobar el resultado esperado.

Este procedimiento permite confirmar que la estructura de dominio, DNS, OUs y cliente unido al dominio funcionan correctamente.