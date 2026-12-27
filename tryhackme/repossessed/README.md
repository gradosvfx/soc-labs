# Repossessed

![Portada del laboratorio](img/01-portada.png)

| | |
|---|---|
| **Plataforma** | TryHackMe · SOC Simulator |
| **Dificultad** | Media |
| **Tema** | Investigación de una intrusión que afecta a varios equipos |
| **SIEM** | Splunk |
| **Resultado** | Todos los verdaderos positivos identificados · 8 de 9 alertas bien clasificadas |

Es mi tercer laboratorio SOC.

> No indico el veredicto de cada alerta ni publico datos, capturas o pasos de la investigación, para respetar las normas de TryHackMe.

## El escenario

Las alertas llegan en tiempo real mientras un ataque avanza por la red de un estudio de videojuegos ficticio. Hay que decidir qué es actividad normal y qué forma parte del ataque, y documentar cada caso.

A diferencia del [laboratorio anterior](../phishing-unfolding/), aquí apenas hay correo: casi todo se investiga con los registros de los equipos.

## Método que seguí

1. **Leer la documentación y las notas del turno anterior**, sin darlas por buenas hasta comprobarlas.
2. **Partir de un dato de la alerta** (un proceso, una IP o un usuario) y buscarlo en Splunk.
3. **Subir al proceso padre** para saber quién lanzó cada orden.
4. **Buscar el mismo indicador en el resto de equipos** para medir el alcance.
5. **Ordenar los hechos por hora** y relacionar las alertas del mismo ataque.
6. **Escribir un informe distinto para cada alerta**, con hechos, objetivo del atacante, acciones e indicadores.

## Búsquedas en Splunk

Todo lo que hizo un proceso, a partir de su identificador:

```spl
index=* "PID" | table _time, EventCode, ProcessId, CommandLine, DestinationIp, QueryName
```

Qué equipos y procesos se conectan a una dirección, y cada cuánto:

```spl
index=* "IP" | table _time, EventCode, ProcessId, SourceIp, DestinationPort, Image
```

Dónde y desde dónde se ha usado una cuenta:

```spl
index=* "CUENTA" | table _time, EventCode, Account_Name, Logon_Type, Source_Network_Address
```

## Eventos de Windows que consulté

| Origen | Evento | Qué registra |
|---|---|---|
| Sysmon | 1 | Proceso creado |
| Sysmon | 3 | Conexión de red |
| Sysmon | 11 | Archivo creado |
| Sysmon | 22 | Consulta DNS |
| PowerShell | 4104 | Código ejecutado por PowerShell |
| Seguridad | 4624 | Inicio de sesión correcto |
| Seguridad | 4648 | Uso de las credenciales de otra cuenta |
| Seguridad | 4697 | Servicio instalado |
| Seguridad | 5140 | Acceso a una carpeta compartida |

## Qué practiqué

- **Relación entre procesos:** seguir la cadena de padres e hijos hasta el origen.
- **Detección de beaconing:** reconocer conexiones que se repiten a intervalos regulares.
- **Seguimiento de una cuenta** entre varios equipos a través de sus inicios de sesión.
- **Lectura de registros de PowerShell** para ver qué hace un script sin ejecutarlo.
- **Correlación:** unir registros de Sysmon, PowerShell y Seguridad en una sola cronología.

## Técnicas MITRE ATT&CK que repasé

| Fase | ID | Técnica |
|---|---|---|
| Ejecución | [T1059.001](https://attack.mitre.org/techniques/T1059/001/) | PowerShell |
| Acceso a credenciales | [T1555](https://attack.mitre.org/techniques/T1555/) | Credentials from Password Stores |
| Reconocimiento interno | [T1087](https://attack.mitre.org/techniques/T1087/) | Account Discovery |
| Movimiento lateral | [T1021](https://attack.mitre.org/techniques/T1021/) | Remote Services |
| Recopilación | [T1560](https://attack.mitre.org/techniques/T1560/) | Archive Collected Data |
| Mando y control | [T1071](https://attack.mitre.org/techniques/T1071/) | Application Layer Protocol |
| Exfiltración | [T1041](https://attack.mitre.org/techniques/T1041/) | Exfiltration Over C2 Channel |

## Qué aprendí

- **Tres preguntas sirven para casi cualquier alerta:** quién lo lanzó, qué hizo y a dónde se conectó.
- **Cada alerta se juzga por sus pruebas.** En un equipo comprometido también hay actividad normal.
- **Las herramientas legítimas también se usan para atacar.** Lo que cuenta es quién las ejecuta y para qué.
- **Un ritmo regular delata a una máquina.** Una persona no se conecta cada pocos segundos exactos.
- **"Limpio" no significa seguro**, tampoco cuando lo dice una herramienta de análisis.
- **Hay que separar lo que se ve de lo que se supone**, y decirlo así en el informe.

## Resultado

![Resumen final](img/02-resultado.png)

Cerré las 9 alertas e identifiqué el 100 % de los verdaderos positivos. Fallé en 1 de los 2 falsos positivos.

El tiempo medio por alerta fue de 2 minutos. Ese dato no incluye todo el análisis: investigué varias alertas a la vez antes de asignármelas y cerrarlas.

## Qué mejoraría

- **Afinar los falsos positivos**, que es donde fallé, igual que en el laboratorio anterior.
- **Ganar soltura con Splunk** para decidir más rápido qué buscar en cada momento.
- **Asignarme las alertas al empezar a investigarlas**, para que los tiempos reflejen el trabajo real.
