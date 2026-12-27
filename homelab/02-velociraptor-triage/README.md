# Triaje remoto de Windows con Velociraptor y CyLR

> **Estado: primera fase terminada.** La actividad analizada es normal y la generé yo mismo, para saber de antemano qué debía encontrar. La siguiente fase será repetirlo con un ataque simulado.

## Resumen

| | |
|---|---|
| **Objetivo** | Recoger evidencias de un Windows 11 a distancia y reconstruir qué hizo un usuario |
| **Herramientas** | Velociraptor 0.75.6 en Docker, CyLR, DB Browser for SQLite |
| **Entorno** | Ubuntu Server 24.04 (servidor) y Windows 11 (equipo analizado), en VirtualBox |
| **Resultado** | Línea de tiempo con historial de navegación, Prefetch y accesos recientes |

## 1. Despliegue

Instalé el servidor de Velociraptor con Docker y el agente en Windows. El equipo aparece conectado:

![Cliente conectado](img/01-cliente-conectado.png)

## 2. Recolección

Añadí a Velociraptor un artefacto personalizado que ejecuta CyLR en el equipo remoto y devuelve un ZIP con las evidencias.

![Artefacto de CyLR](img/02-artefacto-cylr.png)

La recolección tardó unos dos minutos y medio y devolvió un ZIP de unos 107 MB.

![Recolección terminada](img/03-recoleccion.png)

## 3. Línea de tiempo

Los navegadores guardan la hora en microsegundos desde 1601. La he convertido a UTC. Las horas de los archivos son las que muestra Windows, en hora local.

| Fecha y hora | Qué ocurrió | Evidencia |
|---|---|---|
| 27/03/2026 20:25:44 UTC | Búsqueda de «google chrome» | Historial de Edge |
| 27/03/2026 20:25:51 UTC | Página posterior a la descarga de Chrome | Historial de Edge |
| 27/03/2026 21:29 (local) | Ejecución del instalador de Chrome | Prefetch |
| 27/03/2026 20:33:32 UTC | Búsqueda de YouTube | Historial de Chrome |
| 06/04/2026 21:02 (local) | Ejecución de otra versión del instalador | Prefetch |
| 06/04/2026 21:10 (local) | Apertura de `velociraptor_test` | Carpeta Recent |
| 06/04/2026 19:12:51 UTC | Inicio del registro de una cuenta de Google | Historial de Chrome |
| 06/04/2026 19:20:43 UTC | Última visita a YouTube | Historial de Chrome |

![Historial de Edge](img/04-historial-edge.png)

![Historial de Chrome](img/05-historial-chrome.png)

![Prefetch](img/06-prefetch.png)

![Accesos recientes](img/07-recent.png)

## 4. Qué demuestra cada evidencia y qué no

| Evidencia | Permite afirmar | No permite afirmar |
|---|---|---|
| Historial del navegador | Que se visitó una página con ese perfil | Que la descarga terminara: habría que revisar la tabla `downloads` |
| Prefetch | Que el programa se ejecutó | Qué usuario lo ejecutó |
| Acceso directo en Recent | Que el archivo se abrió con ese usuario | Que ese usuario lo creara |
| Carpeta en `C:\Users` | Que esa cuenta tiene perfil en el equipo | Que no existan otras cuentas |

El último punto importa: creé una tercera cuenta (`dylan3`) que no tenía carpeta porque nunca inició sesión. Para encontrarla hay que buscar en el registro SAM y, si la auditoría está activada, en el evento 4720.

## 5. Siguiente fase

- Simular un ataque controlado: PowerShell sospechoso, creación de una cuenta y persistencia.
- Recoger las evidencias de la misma forma.
- Buscar los eventos 4624, 4720 y 4104, y relacionarlos con MITRE ATT&CK.
