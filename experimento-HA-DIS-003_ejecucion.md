# [Ejecución de experimento HA-DIS-003 - Recuperación automática del sistema: incertidumbre](experimento-HA-DIS-003)

## General

| **Titulo del experimento**             | **Capacidad de detección y reparación automática del sistema** |
| -------------------------------------- | ------------------------------------------------------------ |
| Propósito del experimento              | Validar la recuperación automática del sistema a partir de la detección de una falla. |
| Resultados esperados                   | Estadísticas que presenten resultados de detección de fallas y el tiempo que le toma al sistema recuperarse de la falla |
| Recursos requeridos                    | Python,FastAPI, Postgresql, Requests, Docker, Linux, AWS ECS              |
| Elementos de arquitectura involucrados | ASR: ABC debe garantizar que pueda recuperarse de forma automática el sistema para mantener los niveles de disponibilidad.<br />ASR: ABC debe garantizar que se detectan las fallas en el sistema de forma correcta y oportuna. |
| Esfuerzo estimado                      | 22 Horas                                                     |

### Hipótesis

| **Hipótesis de diseño**           |                                                              |
| --------------------------------- | ------------------------------------------------------------ |
| Punto de sensibilidad             | La capacidad del sistema para recuperarse de forma automática en un tiempo máximo de 5 minutos luego de que la falla ha sido detectada. |
| Historia de arquitectura asociada | **HA-DIS-003 - Recuperación automática del sistema<br />** **Como** sistema de monitoreo **cuando** detecto indisponibilidad **dado que** el sistema se encuentra en estado de degradación **quiero que** se inicie una recuperación automática del sistema al estado normal **para** habilitar los servicios lo más pronto posible. **Esto debe suceder** en menos de 5 minutos |
| Nivel de incertidumbre            | Media. Se debe corroborar que cuando falle el sistema y se encuentre indisponible, esta falla será detectada, inmediatamente luego de la detección de dicha falla inicia el proceso de recuperación. El proceso de recuperación no va superar un tiempo de 5 min, con el objetivo que el sistema se encuentre nuevamente en operación normal. |

## Ejecución

### [Video de explicación del experimento](https://youtu.be/n2J94-49AiM)

[Video de explicación del experimento](https://youtu.be/n2J94-49AiM)

### Montaje de infraestructura

1. Se realizó un montaje de [infraestructura como código](https://github.com/miso-alejosaur/Alpaca-ABCJobs/blob/master/infra/cdk/lib/infra-stack.ts)
1. Se hizo la implementación inicial del servicio que permite ponerse en dos modos:
    1. [Healthcheck](https://github.com/miso-alejosaur/Alpaca-ABCJobs/blob/7754300821bdf31fc0f79b46faee3a3dcab83b8c/services/gestion-evaluaciones/src/main.py#L40): usado por el load balancer para determinar si el servicio está saludable
    1. [Modo healthy](https://github.com/miso-alejosaur/Alpaca-ABCJobs/blob/7754300821bdf31fc0f79b46faee3a3dcab83b8c/services/gestion-evaluaciones/src/main.py#L32): El servicio responde con un mensaje de servicio saludable en su healthcheck
    1. [Modo unhealthy](https://github.com/miso-alejosaur/Alpaca-ABCJobs/blob/7754300821bdf31fc0f79b46faee3a3dcab83b8c/services/gestion-evaluaciones/src/main.py#L26): El servicio responde con un mensaje de servico degradado en su healthcheck

1. Se realizó un [script que permite ejecutar todo el experimento](https://github.com/miso-alejosaur/Alpaca-ABCJobs/blob/7754300821bdf31fc0f79b46faee3a3dcab83b8c/experimento/recuperacion.py#L1)
    1. Coloca el servicio en modo unehalthy y almacena el estado.
    1. Manda en un loop un request cada ~300ms para verificar el estado del servicio y almacena el estado.
    1. Cuando el servicio se recupera, almacena el estado.
    1. Todos los datos almacenados los guarda en un archivo csv.
    1. Imprime datos de los resultados del experimento: tiempo de recuperación, tiempo de degradación, tiempo de detección, etc.

### Diagrama de secuencia del Experimento

```mermaid
sequenceDiagram
    participant cl as Cliente HTTP (Script Python)
    participant lb as Load Balancer
    participant eval as Gestión de Evaluaciones

    loop Every 30 seconds
        lb --> eval: Helalthcheck
        eval ->> lb: Estado de Salud
    end

    cl -->> lb: Request poniendo servicio en modo unhealthy
    lb -->> eval: Request poniendo servicio en modo unhealthy
    loop Every 300ms
        cl ->> lb: Consultar estado del servicio
        lb ->> eval: Consultar estado del servicio
        eval -->> lb: Estado del servicio
        lb -->> cl: Estado del servicio
    end
    eval -->> lb: Response con evidencia de reemplazo de servicio en estado healthy
    lb -->> cl: Response con evidencia de reemplazo de servicio en estado healthy
```

### Análisis de Resultados

A través de nuestro experimento, identificamos que el tiempo de recuperación está estrechamente relacionado con la configuración del "healthcheck" en el load balancer de nuestra infraestructura. Con este entendimiento, decidimos llevar a cabo pruebas con dos configuraciones distintas.

**Configuración Predeterminada (1):**

| Parámetro            | Valor      |
| -------------------- | ---------- |
| Intervalo            | 30 segundos|
| Timeout              | 5 segundos |
| Umbral de no salud   | 2          |
| Umbral de salud      | 2          |

**Configuración Modificada (2):** 
(Esta configuración se diseñó con el objetivo de reducir el tiempo de recuperación)

| Parámetro            | Valor       |
| -------------------- | ----------  |
| Intervalo            | 10 segundos |
| Timeout              | 5 segundos  |
| Umbral de no salud   | 2           |
| Umbral de salud      | 2           |

De estas pruebas, derivamos tres métricas esenciales:

1. **Tiempo de Recuperación:** Duración desde que el sistema entra en un estado "no saludable" hasta que se restaura a un estado "saludable" en una nueva instancia.
1. **Tiempo de Remoción:** Duración desde que el sistema entra en un estado "no saludable" hasta que la instancia problemática se retira.
1. **Tiempo de Reemplazo:** Duración desde que el sistema entra en un estado "no saludable" hasta que se sustituye la instancia y esta retorna un estado "saludable".

Basándonos en estas métricas, realizamos tres mediciones para cada configuración:

| Config. | Tiempo de Recuperación | Tiempo de Remoción | Tiempo de Reemplazo |
| ------- | ---------------------- | ------------------ | ------------------- |
| 1.1     | 209s                   | 109s               | 99s                 |
| 1.2     | 172s                   | 101s               | 70s                 |
| 1.3     | 171s                   | 103s               | 68s                 |
| 2.1     | 140s                   | 81s                | 59s                 |
| 2.2     | 155s                   | 77s                | 78s                 |
| 2.3     | 123s                   | 65s                | 58s                 |

Nuestros datos revelan que, con la configuración predeterminada (1), el tiempo promedio de recuperación ronda los 200 segundos. Al ajustar la configuración (2), logramos reducir el tiempo en aproximadamente 50 segundos. Esta optimización es significativa, ya que nos permite alcanzar una recuperación en solo la mitad del tiempo estipulado en el ASR, brindándonos un margen adicional en caso de que la infraestructura experimente retrasos.

#### Impactos en la arquitectura

El experimento HA-DIS-003 nos ha brindado insights valiosos respecto a cómo nuestra arquitectura responde frente a fallos. Uno de los principales descubrimientos es la capacidad innata del sistema de recuperarse de fallos sin la necesidad de tener instancias en espera o "hot standby". Esta característica no solo es coste-eficiente, sino que también maximiza el uso de recursos, permitiendo que la infraestructura sea más sostenible y manejable a largo plazo.

Antes de este experimento, había una cierta incertidumbre sobre si la arquitectura podría sostenerse adecuadamente bajo escenarios de falla. Ahora, al haber clarificado y probado cómo se comporta y recupera el sistema, nos sentimos más seguros sobre la robustez y confiabilidad del diseño arquitectónico que hemos escogido.

La habilidad de configurar nuestro sistema para una rápida recuperación, y entender cuán rápido puede hacerlo, no solo nos brinda la ventaja de reducir los tiempos de inactividad, sino que también confirma que hemos tomado una decisión arquitectónica acertada. Esta certeza nos permite avanzar en el desarrollo y despliegue del sistema con más confianza, sabiendo que nuestros usuarios experimentarán mínimas interrupciones y que el sistema puede auto-recuperarse en tiempos aceptables, garantizando así una experiencia de usuario fluida y confiable.

### Evidencias

Load Balancer:  

![image](https://github.com/muniter/Alpaca-ABCJobs/assets/9699804/41a327b2-536e-4621-aa8e-ae941d0f4db4)

ECS Servicio:  

![image](https://github.com/muniter/Alpaca-ABCJobs/assets/9699804/4e24109c-8c98-45bb-8e2e-e25c4c7e9686)

Resultados del Script:

![image](https://github.com/muniter/Alpaca-ABCJobs/assets/9699804/788d0025-0a1d-4d6c-ac0f-9f68aff357f5)

Evidencias de proceso de recuperación por eventos:

![image](https://github.com/muniter/Alpaca-ABCJobs/assets/9699804/2c1d472c-889c-4284-a6bb-4b81825aa78b)

Evidencias de mediciones de tiempos:

[Archivo comprimido con csv de cada medición](./evidencias_experimento.zip)
