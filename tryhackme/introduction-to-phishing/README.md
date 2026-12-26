# Introduction to Phishing

![Portada del laboratorio](img/01-portada.png)

| | |
|---|---|
| **Plataforma** | TryHackMe · SOC Simulator |
| **Dificultad** | Fácil |
| **Tema** | Triaje de alertas de phishing |
| **SIEM** | Splunk |
| **Resultado** | 3 alertas cerradas, las 3 bien clasificadas |

Fue mi primer laboratorio SOC. Lo hice de forma guiada, con un asistente de IA como tutor, que me ayudó con los pasos y con la redacción de los informes en inglés.

> Los datos del escenario están tapados y no indico el veredicto de cada alerta, para respetar las normas de TryHackMe.

## El escenario

Trabajas como analista en el SOC de una empresa ficticia. Van llegando alertas de correo y de firewall, y hay que investigarlas, decidir si son verdaderos o falsos positivos, escribir un informe y valorar si se escalan.

Elegí **Splunk** como SIEM.

![Elección del SIEM](img/02-eleccion-siem.png)

## Método que seguí

1. **Priorizar** por gravedad y, a igual gravedad, por antigüedad.
2. **Asignarme la alerta** y leerla: remitente, destinatario, enlace y hora.
3. **Buscar en Splunk** si alguien abrió el enlace y qué hizo el firewall.
4. **Identificar** al usuario y su equipo con la documentación de la empresa.
5. **Decidir** si es verdadero o falso positivo y si hay que escalar.
6. **Escribir el informe** con hechos, motivos, acciones recomendadas e indicadores.

## Búsquedas en Splunk

Todo lo relacionado con un enlace o dominio sospechoso, tanto el correo como las conexiones:

```spl
index=* "dominio-sospechoso.ejemplo"
```

Toda la actividad de un equipo, para ver qué hizo antes y después:

```spl
index=* "IP_DEL_EQUIPO"
```

El campo que más me ayudó fue `Action`: indica si el firewall permitió (`allowed`) o bloqueó (`blocked`) la conexión.

![Búsqueda en Splunk](img/03-busqueda-splunk.png)

## Comprobación con fuentes externas

Contrasté los indicadores con herramientas públicas para apoyar las decisiones.

**VirusTotal: 3 de 93 motores marcan la URL como phishing.** Es una puntuación baja, así que la tomé como apoyo y no como prueba única. Al ser un enlace de un ejercicio, el resultado puede estar influido por otros usuarios.

![URL con detecciones en VirusTotal](img/04-virustotal-url-detectada.png)

**VirusTotal: 0 de 93 en otra URL.** Que no haya detecciones no significa que sea segura.

![URL sin detecciones en VirusTotal](img/05-virustotal-sin-detecciones.png)

**Cisco Talos: reputación desconocida.** *Unknown* quiere decir que no hay datos, no que sea de fiar.

![Reputación desconocida en Cisco Talos](img/06-talos-sin-datos.png)

**AbuseIPDB: 0 % de riesgo, pero 7.585 denuncias.** La puntuación baja con el tiempo si no hay denuncias recientes. Hay que leer el historial, no solo el número grande.

![Historial en AbuseIPDB](img/07-abuseipdb-historial.png)

## Técnicas MITRE ATT&CK relacionadas

| ID | Técnica |
|---|---|
| [T1566.002](https://attack.mitre.org/techniques/T1566/002/) | Phishing: Spearphishing Link |
| [T1204.001](https://attack.mitre.org/techniques/T1204/001/) | User Execution: Malicious Link |

## Qué aprendí

- **Bloqueado no es falso positivo.** Si la amenaza era real, la alerta tenía razón aunque el firewall la parase.
- **Permitido hacia un sitio malicioso puede requerir escalado.** El usuario pudo introducir sus credenciales y hay que actuar rápido.
- **Las señales del correo importan:** prisa, remitentes que imitan a una marca, letras cambiadas por números y enlaces acortados.
- **Dos correos parecidos se comparan** por remitente, destinatario y enlace antes de juzgarlos.
- **Las herramientas ayudan, pero decide el analista.** Un resultado limpio no cierra un caso.
- **Hay que decir lo que no se sabe.** Sin registros del equipo no se puede afirmar que esté limpio.

## Resultado

![Resumen final](img/08-resultado.png)

En este laboratorio di prioridad a **aprender, no a ir rápido**. Dediqué tiempo a entender cada alerta, a consultar fuentes externas como VirusTotal, Cisco Talos y AbuseIPDB, y a preguntarme qué es importante saber y hacer en un SOC antes de tomar una decisión.

Aun así, el tiempo de resolución bajó de 17,8 minutos en la primera alerta que cerré a 6,2 en la última. El escenario terminó antes de que cerrara todas las alertas de la cola.

## Qué mejoraría

- Explicar mejor en los informes la intención del atacante.
- Indicar siempre en qué red está el equipo afectado.
