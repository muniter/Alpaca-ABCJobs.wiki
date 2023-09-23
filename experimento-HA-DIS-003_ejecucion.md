# Ejecución de experimento HA-DIS-003 - Recuperación automática del sistema: incertidumbre

## General

| **Titulo del experimento**             | **Capacidad de detección y reparación automática del sistema** |
| -------------------------------------- | ------------------------------------------------------------ |
| Propósito del experimento              | Validar la recuperación automática del sistema a partir de la detección de una falla. |
| Resultados esperados                   | Estadísticas que presenten resultados de detección de fallas y el tiempo que le toma al sistema recuperarse de la falla |
| Recursos requeridos                    | Python,FastAPI, Postgresql, Requests, Docker, Linux, AWS ECS              |
| Elementos de arquitectura involucrados | ASR: ABC debe garantizar que pueda recuperarse de forma automática el sistema para mantener los niveles de disponibilidad.<br />ASR: ABC debe garantizar que se detectan las fallas en el sistema de forma correcta y oportuna. |
| Esfuerzo estimado                      | 22 Horas                                                     |

## Ejecución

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

### Evidencias

Load Balancer:  

![image](https://github.com/muniter/Alpaca-ABCJobs/assets/9699804/41a327b2-536e-4621-aa8e-ae941d0f4db4)

ECS Servicio:  

![image](https://github.com/muniter/Alpaca-ABCJobs/assets/9699804/4e24109c-8c98-45bb-8e2e-e25c4c7e9686)

Resultados del Script:

![image](https://github.com/muniter/Alpaca-ABCJobs/assets/9699804/788d0025-0a1d-4d6c-ac0f-9f68aff357f5)

Evidencias de proceso de recuperación por eventos:

![image](https://github.com/muniter/Alpaca-ABCJobs/assets/9699804/2c1d472c-889c-4284-a6bb-4b81825aa78b)


### Resultados

En la experiencia encontramos que el tiempo de recuperación está principalmente influenciado por la configuración del healthcheck en load balancer (monitor) de la infraestructura. Por lo cual realizamos el experimento en dos configuraciones.

La configuración 1, que es por defecto es:

| Parametro           | Valor      |
| ---                 | ---        |
| Interval            | 30 seconds |
| Timeout             | 5 seconds  |
| Unhealthy threshold | 2          |
| Healthy threshold   | 2          |

La configuración 2, que es la que se usó en el experimento buscando reducir el tiempo de recuperación es:

| Parametro           | Valor      |
| ---                 | ---        |
| Interval            | 10 seconds |
| Timeout             | 5 seconds  |
| Unhealthy threshold | 2          |
| Healthy threshold   | 2          |

A partir del experimento tomamos 3 métricas:

1. Tiempo de recuperación: Tiempo que toma el sistema desde que está en modo unhealthy hasta healthy nuevamente en una nueva instancia.
1. Tiempo de remoción: Tiempo que toma el sistema desde que está en modo unhealthy hasta que la instancia es removida.
1. Tiempo de reemplazo: Tiempo que toma el sistema desde que está en modo unhealthy hasta que la instancia es reemplazada y responde en modo healthy.



Tiempo de recuperación: 172 segundos
Tiempo de remoción: 101 segundos
Tiempo de reemplazo (entre unresponsive a healthy): 70 segundos

| Configuración | Tiempo de recuperación | Tiempo de remoción | Tiempo de reemplazo |
| ---           | ---                    | ---                | ---                 |
| 1.1           | 209s                   | 109s               | 99s                 |
| 1.2           | 172s                   | 101s               | 70s                 |
| 1.3           | 127s                   | 69s                | 58s                 |
| 2.1           | 140s                   | 81s                | 59s                 |
<!-- | 2.2           | 90s                    | 90s                | 90s                 | -->
<!-- | 2.3           | 90s                    | 90s                | 90s                 | -->
