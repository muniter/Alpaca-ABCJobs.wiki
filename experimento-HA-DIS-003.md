# Diseño de Experimento

## HA-DIS-003 - Recuperación automática del sistema: incertidumbre

### General

| **Titulo del experimento**             | **Capacidad de detección y reparación automática del sistema** |
| -------------------------------------- | ------------------------------------------------------------ |
| Propósito del experimento              | Validar la recuperación automática del sistema a partir de la detección de una falla. |
| Resultados esperados                   | Estadísticas que presenten resultados de detección de fallas y el tiempo que le toma al sistema recuperarse de la falla |
| Recursos requeridos                    | Python,FastAPI, Postgresql, Requests, Docker, Linux, AWS ECS              |
| Elementos de arquitectura involucrados | ASR: ABC debe garantizar que pueda recuperarse de forma automática el sistema para mantener los niveles de disponibilidad.<br />ASR: ABC debe garantizar que se detectan las fallas en el sistema de forma correcta y oportuna. |
| Esfuerzo estimado                      | 25 Horas                                                     |

### Hipótesis

| **Hipótesis de diseño**           |                                                              |
| --------------------------------- | ------------------------------------------------------------ |
| Punto de sensibilidad             | La capacidad del sistema para recuperarse de forma automática en un tiempo máximo de 10 minutos luego de que la falla ha sido detectada. |
| Historia de arquitectura asociada | **HA-DIS-003 - Recuperación automática del sistema<br />** **Como** sistema de monitoreo **cuando** detecto indisponibilidad **dado que** el sistema se encuentra en estado de degradación **quiero que** se inicie una recuperación automática del sistema al estado normal **para** habilitar los servicios lo más pronto posible. **Esto debe suceder** en menos de 10 minutos |
| Nivel de incertidumbre            | Media. Se debe corroborar que cuando falle el sistema y se encuentre indisponible, esta falla será detectada, inmediatamente luego de la detección de dicha falla inicia el proceso de recuperación. El proceso de recuperación no va superar un tiempo de 10 min, con el objetivo que el sistema se encuentre nuevamente en operación normal. |

#### Estilos y Tácticas de Arquitectura

| **Estilos de Arquitectura asociados al experimento**         | **Análisis (Atributos de calidad que favorece y desfavorece)** |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| Componente y Conector: (SOA) Arquitectura orientada a servicios (micro servicios) | Favorece: Disponibilidad y Escalabilidad<br />Desfavorece:  Rendimiento y Facilidad de mantenimiento. |

### Componentes y conectores

| **Tácticas de Arquitectura asociadas al experimento** | **Descripción**                                              |
| ----------------------------------------------------- | ------------------------------------------------------------ |
| Detección de fallas / Monitor                         | El componente API Gateway realiza health checks a los microservicios para detectar fallas y redirigir el tráfico a instancias saludables. |
| Detección de fallas / Múltiples instancias:           | Al tener múltiples instancias de cada procesamiento, si una falla, puede ser reemplazada por la infraestructura y el sistema puede seguir operando con normalidad. |

| **Listado de componentes involucrados en el experimento** |                                         |                         |
| --------------------------------------------------------- | --------------------------------------- | ----------------------- |
| **Microservicio**                                         | **Propósito y comportamiento esperado** | **Tecnología asociada** |
| API Gateway                                               | Se espera que a través del subproceso de monitoreo detecte una falla e informe al sistema                                        | Python, FastAPI, Requests  |
| AWS ECS                                                   | Se espera que el servicio ECS sea informado de la falla e inicie el proceso de reemplazo de instancias | Docker, AWS ECS |
| Proceso de gestión                                        | Se espera que la disponibilidad del servicio se reestablezca en menos de 10 minutos |                         | Python, FastAPI            |

| **Listado de conectores involucrados en el experimento** |                                         |                         |
| -------------------------------------------------------- | --------------------------------------- | ----------------------- |
| **Conector**                                             | **Comportamiento deseado en el experimento** | **Tecnología asociada** |
| Entre el cliente web/movil y el API Gateway. HTTP        | Reciba las peticiones satisfactoriamente | HTTP, TPC/IP, Python, FastAPI, Requests |
| Entre la API y los micro-servicios. HTTP                 | Detecte servicio no disponible inicialmente, posteriormente se conecte satisfactoriamente | HTTP                    |

### Tecnologías

| **Tecnologías asociadas al experimento** | **Justificación**               |
| ---------------------------------------- | ------------------------------- |
| Lenguajes de programación                | Python                          |
| Plataforma de despliegue                 | AWS, Linux Containers, Docker   |
| Bases de datos                           | Postgresql                      |
| Herramientas de análisis                 | Google Sheets, Jupyter Notebook |
| Librerías                                | Request, Postgresql             |
| Frameworks de desarrollo                 | Fast API                        |

### Distribución de actividades por esfuerzo de cada integrante


| Integrante | Tareas a realizar                                            | Esfuerzo estimado h/h  |
| ---------- | ------------------------------------------------------------ | ---------------- |
|            |     Configuración de AWS API Gateway                         |                 1|
|            |     Configuración de AWS ECS                                 |                 2|
|            |                              |                 |
|            |                              |                 |
|            |                              |                 |
|            |                              |                 |
|            |                              |                 |
|            | Definición de escenarios                                     |                 4|
|            | Ejecución del experimento y análisis de resultados           |                 4|
|            |                                                   Total:     |                25|


