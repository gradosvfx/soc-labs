# SOC Labs

Laboratorios de análisis SOC que voy haciendo mientras me formo como analista. En cada uno explico **qué practiqué, qué método seguí, qué herramientas usé y qué aprendí**.

> **Nota:** las normas de TryHackMe no permiten publicar soluciones de contenido activo. Por eso aquí no hay respuestas ni veredictos por alerta, y los datos del escenario aparecen tapados en las capturas.

> > **Uso de IA:** en los laboratorios de TryHackMe me apoyo en un asistente de IA para aprender el método y redactar los informes en inglés.

## Índice

### Homelab

| Laboratorio | Tema | Herramientas |
|---|---|---|
| [Wazuh y Suricata](homelab/01-wazuh-suricata-lab/) | Despliegue de un SIEM y un IDS, y triaje de eventos | Wazuh, Suricata |
| [Triaje remoto de Windows](homelab/02-velociraptor-triage/) | Recolección de evidencias y línea de tiempo | Velociraptor, CyLR |

### TryHackMe

| Laboratorio | Plataforma | Tema | Dificultad | Herramientas |
|---|---|---|---|---|
| [Introduction to Phishing](tryhackme/introduction-to-phishing/) | TryHackMe · SOC Simulator | Triaje de alertas de phishing | Fácil | Splunk, VirusTotal, Cisco Talos, AbuseIPDB |
| [Phishing Unfolding](tryhackme/phishing-unfolding/) | TryHackMe · SOC Simulator | Del phishing a la exfiltración de datos | Media | Splunk, Sysmon, PowerShell, análisis de adjuntos |
| [Repossessed](tryhackme/repossessed/) | TryHackMe · SOC Simulator | Intrusión en varios equipos, del acceso inicial al robo de datos | Media | Splunk, Sysmon, PowerShell, registros de Windows |

## Estructura

Cada laboratorio tiene su carpeta con:

- `README.md`: explicación del caso, método y aprendizajes
- `img/`: capturas

## Sobre mí

Soy Dylan Grados, perfil junior de ciberseguridad interesado en SOC y Blue Team.

- Portfolio: [gradosvfx.github.io](https://gradosvfx.github.io)
- LinkedIn: [linkedin.com/in/gradosvfx](https://www.linkedin.com/in/gradosvfx)
- Write-ups de CTF: [ctf-writeups](https://github.com/gradosvfx/ctf-writeups)
