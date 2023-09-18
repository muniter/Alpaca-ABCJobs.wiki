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

### Evidencias

Load Balancer:  

![image](https://github.com/muniter/Alpaca-ABCJobs/assets/9699804/41a327b2-536e-4621-aa8e-ae941d0f4db4)

ECS Servicio:  

![image](https://github.com/muniter/Alpaca-ABCJobs/assets/9699804/4e24109c-8c98-45bb-8e2e-e25c4c7e9686)

Resultados del Script:

![image](https://github.com/muniter/Alpaca-ABCJobs/assets/9699804/788d0025-0a1d-4d6c-ac0f-9f68aff357f5)

Evidencias de proceso de recuperación por eventos:

![image](https://github.com/muniter/Alpaca-ABCJobs/assets/9699804/2c1d472c-889c-4284-a6bb-4b81825aa78b)

