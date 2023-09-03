# Diseño de Experimento

## HA-DIS-003 - Recuperación automática del sistema: incertidumbre

### General

| **Titulo del experimento**             | **Validación de tácticas disponibilidad para favorecer la detección y reparación automática del sistema ** |
| -------------------------------------- | ------------------------------------------------------------ |
| Propósito del experimento              | Validar la recuperación automática del sistema a partir de la detección de una falla. |
| Resultados esperados                   | Estadísticas que presenten resultados de detección de fallas y el tiempo que le toma al sistema recuperarse de la falla |
| Recursos requeridos                    | Python,FastAPI, Sqlite, Requests, Docker, Linux              |
| Elementos de arquitectura involucrados | ASR: ABC debe garantizar que pueda recuperarse de forma automática el sistema para mantener los niveles de disponibilidad.<br />ASR: ABC debe garantizar que se detectan las fallas en el sistema de forma correcta y oportuna. |
| Esfuerzo estimado                      | 20 Horas                                                     |

### Hipótesis

| **Hipótesis de diseño**           |                                                              |
| --------------------------------- | ------------------------------------------------------------ |
| Punto de sensibilidad             | Responsabilidad del monitor para detectar una falla que permita al sistema recuperar automáticamente. |
| Historia de arquitectura asociada | **HA-DIS-003 - Recuperación automática del sistema<br />** **Como** sistema de monitoreo **cuando** detecto indisponibilidad **dado que** el sistema se encuentra en estado de degradación **quiero que** se inicie una recuperación automática del sistema al estado normal **para** habilitar los servicios lo más pronto posible. **Esto debe suceder** en menos de 10 minutos |
| Nivel de incertidumbre            | Media                                                        |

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
|                                                           |                                         |                         |
|                                                           |                                         |                         |
|                                                           |                                         |                         |
|                                                           |                                         |                         |

| **Listado de conectores involucrados en el experimento** |                                         |                         |
| -------------------------------------------------------- | --------------------------------------- | ----------------------- |
| **Microservicio**                                        | **Propósito y comportamiento esperado** | **Tecnología asociada** |
|                                                          |                                         |                         |
|                                                          |                                         |                         |
|                                                          |                                         |                         |
|                                                          |                                         |                         |

### Tecnologías

| **Tecnologías asociadas al experimento** | **Justificación**               |
| ---------------------------------------- | ------------------------------- |
| Lenguajes de programación                | Python                          |
| Plataforma de despliegue                 | Local, Linux Containers, Docker |
| Bases de datos                           | Sqlite                          |
| Herramientas de análisis                 | Google Sheets, Jupyter Notebook |
| Librerías                                | Request, SQLite                 |
| Frameworks de desarrollo                 | Fast API                        |
