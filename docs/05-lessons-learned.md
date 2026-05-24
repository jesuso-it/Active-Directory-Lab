# Lecciones aprendidas

## Objetivo del documento

Recopilar los principales aprendizajes obtenidos durante la implementación del laboratorio de Active Directory, DNS y GPO en Windows Server.

Este documento resume los puntos técnicos más importantes, las validaciones realizadas, los errores comunes que pueden aparecer y posibles mejoras para futuras ampliaciones del laboratorio.

---

## Resumen del laboratorio

En este laboratorio se implementó un entorno básico de Active Directory con el objetivo de practicar la administración centralizada de usuarios, equipos y políticas en un dominio Windows.

El entorno quedó compuesto por:

| Elemento | Descripción |
|---|---|
| Dominio | ortega-lab.local |
| Controlador de dominio | dc01 |
| Cliente Windows | win-client-01 |
| DNS interno | dc01 - 192.168.10.50 |
| Red de laboratorio | 192.168.10.0/24 |
| Gateway | 192.168.10.2 |

Durante el laboratorio se configuraron y validaron los siguientes componentes:

- Controlador de dominio.
- DNS interno.
- Unidades organizativas.
- Usuarios de prueba.
- Grupos de seguridad.
- Cliente Windows unido al dominio.
- GPO aplicada sobre una OU.
- Validaciones mediante comandos.

---

## Aprendizajes principales

### 1. Active Directory depende fuertemente de DNS

Uno de los aprendizajes más importantes del laboratorio es que DNS es una pieza crítica para el correcto funcionamiento de Active Directory.

Si el cliente no utiliza como DNS principal el controlador de dominio, pueden aparecer problemas como:

- Error al unir el equipo al dominio.
- Problemas para localizar el controlador de dominio.
- Fallos en la aplicación de GPO.
- Errores de autenticación.
- Resolución incorrecta de nombres internos.

Por este motivo, el cliente `win-client-01` fue configurado con el DNS principal apuntando a:

```text
192.168.10.50
```

