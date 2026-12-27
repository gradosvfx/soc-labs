# Laboratorio SOC con Wazuh y Suricata

Montaje de un pequeño laboratorio de monitorización y triaje de los primeros eventos que generó.

## Resumen

| | |
|---|---|
| **Objetivo** | Desplegar un SIEM y un IDS, y aprender a distinguir actividad normal de algo sospechoso |
| **Herramientas** | Wazuh (agente 4.14.3), Suricata 8.0.3, Ubuntu Server 24.04, VirtualBox |
| **Resultado** | Agente conectado, eventos revisados y puntos de mejora detectados |
| **Origen** | Práctica del Curso de Especialización en Ciberseguridad, adaptada para este portfolio |

## Arquitectura

```mermaid
flowchart LR
    subgraph V[dgrados-vuln · 172.20.120.50]
        S[Suricata]
        A[Agente Wazuh]
    end
    subgraph C[dgrados-core · 172.20.120.254]
        W[Servidor Wazuh]
    end
    S --> F[fast.log]
    A --> W
```

Suricata vigila el tráfico de red. El agente de Wazuh envía los eventos del sistema al servidor. En esta fase, las alertas de Suricata se revisan en su propio registro (`fast.log`).

## Despliegue

1. Instalé el servidor de Wazuh con su asistente, con todos los componentes en una máquina.
2. Instalé Suricata desde el repositorio oficial de OISF en la segunda máquina.
3. Instalé el agente de Wazuh en esa máquina y lo conecté al servidor.
4. Comprobé que los servicios funcionaban y que el agente aparecía activo.

![Agente activo y estado del equipo](img/01-agente-y-estado.png)

## Triaje de eventos

| Origen | Evento | Análisis | Decisión |
|---|---|---|---|
| Suricata `2013504` | Tráfico de `apt` hacia el puerto 80 | Coincide con la instalación de paquetes que estaba haciendo. Prioridad 3 y clasificado como *Not Suspicious Traffic* | Actividad legítima. Cerrar |
| Wazuh `5402` | Uso de `sudo` | Usuario, máquina y hora corresponden a mi sesión de administración | Actividad legítima. Cerrar |
| Wazuh `2902` y `2904` | Paquetes instalados | Coincide con los cambios que hice en la máquina | Actividad legítima. Cerrar |
| Wazuh `19004` | Menos del 50 % en la auditoría CIS | No es un ataque, pero indica una configuración mejorable | Pasar a tareas de mejora |

### Alertas de Suricata

![Alertas de Suricata](img/02-alertas-suricata.png)

Hay 20 líneas, pero solo dos conexiones distintas: la misma regla salta varias veces en cada una. Contar alertas sin agruparlas haría parecer que ocurre mucho más.

### Eventos en Wazuh

![Eventos de sudo y sesiones](img/03-eventos-sudo.png)

![Eventos de paquetes y auditoría CIS](img/04-eventos-paquetes-cis.png)

**Cuándo escalaría estos mismos eventos:** un `sudo` de un usuario o a una hora inesperados, un paquete que nadie reconoce o tráfico de `apt` hacia un destino que no sea un repositorio configurado.

## Estado de seguridad del equipo

Wazuh también revisó la máquina monitorizada:

- **Auditoría CIS:** 45 %, con 109 comprobaciones superadas y 128 fallidas.
- **Vulnerabilidades:** 3 críticas y 154 altas. El paquete con más avisos es el núcleo de Linux.

Lo primero sería actualizar el sistema, revisar las tres críticas y volver a medir.

## Limitaciones y siguientes pasos

- Enviar las alertas de Suricata (`eve.json`) a Wazuh para verlas en un solo sitio.
- Analizar tráfico malicioso. Ya he procesado una captura de XWorm, pero todavía no ha generado alertas y estoy buscando la causa.
- Actualizar el equipo y comparar el resultado de la auditoría.

## Qué he aprendido

- La mayoría de los primeros eventos son actividad normal. El trabajo está en demostrarlo, no en suponerlo.
- El nivel de una alerta no basta: hace falta saber quién, cuándo y por qué.
- Un SIEM también sirve para encontrar configuraciones débiles antes de que haya un ataque.
