# Phishing Unfolding

![Portada del laboratorio](img/01-portada.png)

| | |
|---|---|
| **Plataforma** | TryHackMe · SOC Simulator |
| **Dificultad** | Media |
| **Tema** | Investigación de un ataque que empieza con un phishing |
| **SIEM** | Splunk |
| **Resultado** | Todos los verdaderos positivos identificados · 18 de 19 alertas cerradas bien clasificadas |

Es mi segundo laboratorio SOC. Lo hice de forma guiada, con un asistente de IA como tutor, que me ayudó con los pasos, las búsquedas y la redacción de los informes en inglés.

> Los datos del escenario están tapados. No indico el veredicto de cada alerta ni publico capturas o pasos de la investigación, para respetar las normas de TryHackMe.

## El escenario

Las alertas llegan en tiempo real mientras un ataque avanza dentro de la red de una empresa ficticia. Hay que separar el ruido de lo importante, reconstruir lo que hace el atacante y documentarlo.

A diferencia del [laboratorio anterior](../introduction-to-phishing/), aquí el caso no termina en el correo: también hay que analizar lo que pasa dentro del equipo.

## Método que seguí

1. **Leer el procedimiento del SOC** para saber cómo clasifica y cuándo escala.
2. **Descartar el ruido:** publicidad y procesos normales de Windows.
3. **Analizar el adjunto sospechoso** en una máquina virtual aislada.
4. **Vigilar el equipo afectado** en Splunk, sin esperar a la siguiente alerta.
5. **Reconstruir la cronología** y relacionar las alertas del mismo ataque.
6. **Escribir los informes** con hechos, objetivo del atacante, acciones e indicadores.

## Búsquedas en Splunk

Todo lo relacionado con un equipo, un usuario o un archivo, en una sola búsqueda:

```spl
index=* ("EQUIPO" OR "USUARIO" OR "ARCHIVO")
```

Solo los programas que se han ejecutado en un equipo, ordenados en columnas:

```spl
index=* "EQUIPO" "Process Create" | table _time, process.parent.name, process.command_line
```

La columna del proceso padre fue la clave: cuando el padre pasa a ser `powershell.exe`, las órdenes ya no son del usuario.

## Qué practiqué

- **Análisis de archivos en un entorno aislado:** obtener sus hashes, comprobar su tipo real y ver su contenido sin ejecutarlo.
- **Lectura de scripts:** usar `Get-Content` para revisar el código de PowerShell sin lanzarlo.
- **Relación entre procesos:** distinguir los procesos normales de Windows de los que no encajan por su padre, su ruta o su momento.
- **Análisis de PowerShell y DNS:** reconocer órdenes que descargan código en memoria y consultas DNS con nombres largos o codificados.
- **Correlación:** unir alertas sueltas en una sola cronología.

## Técnicas MITRE ATT&CK que repasé

| Fase | ID | Técnica |
|---|---|---|
| Acceso inicial | [T1566](https://attack.mitre.org/techniques/T1566/) | Phishing |
| Ejecución | [T1059.001](https://attack.mitre.org/techniques/T1059/001/) | PowerShell |
| Reconocimiento interno | [T1087](https://attack.mitre.org/techniques/T1087/) | Account Discovery |
| Exfiltración | [T1048](https://attack.mitre.org/techniques/T1048/) | Exfiltration Over Alternative Protocol |

## Qué aprendí

- **"Limpio" no significa seguro.** El resultado de una herramienta es una pista, no un veredicto.
- **La gravedad de la alerta no lo es todo.** Una alerta baja puede ser el inicio de un ataque serio.
- **No hay que esperar a la siguiente alerta.** Vigilar el equipo afectado me permitió adelantarme.
- **Las alertas sueltas cuentan una historia** cuando se ordenan por hora y por proceso padre.
- **Una orden normal puede ser maliciosa** según quién la lanza y en qué momento.
- **Un script sospechoso se lee, no se ejecuta.**

## Resultado

![Resumen final](img/02-resultado.png)

Identifiqué el 100 % de los verdaderos positivos. Fallé en 1 de los 4 falsos positivos que cerré: marqué como amenaza un correo que el laboratorio consideraba spam. El escenario terminó antes de que cerrara el resto del ruido.

El tiempo medio por alerta bajó de 13 minutos en el primer laboratorio a 2 en este, en parte porque varias alertas eran del mismo ataque.

## Qué mejoraría

- **Evitar informes duplicados.** Usé el mismo texto para varias alertas del mismo tipo; cada informe debería aportar su propio detalle.
- **Explicar por qué el atacante elige cada técnica**, no solo describir lo que hizo.
- **Afinar la diferencia entre spam y amenaza real.**
