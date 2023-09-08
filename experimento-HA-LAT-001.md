# Diseño de Experimento

## HA-LAT-001 - Latencia en evaluación de correctitud de una respuesta enviada en examen teórico

### General

| **Titulo del experimento**             | Capacidad de componente "Gestor de evaluaciones" para mantener el tiempo de evaluación de correctitud de respuesta  |
| -------------------------------------- | ------------------------------------------------------------                                                                         |
| Propósito del experimento              | Identificar la métrica asociada al componente donde al incrementar la carga ya no se logre cumplir el requisito de calidad asociado a la evaluación de correctitud de respuesta |
| Resultados esperados                   | Valor porcentual de procesamiento del componente "Gestor de evaluaciones" para el cual ya no se cumple el requisito de calidad |
| Recursos requeridos                    | AWS (ECS, Fargate, Elastic Cache, RDS), Linux, Docker, Python, FastAPI, PostgresSQL, Requests |
| Elementos de arquitectura involucrados | ASR: ABC Jobs debe evaluar la correctitud de una respuesta en menos de 0.3 segundos   |
| Esfuerzo estimado                      | 20 Horas   |

La secuencia de pasos es la siguiente, y se busca que ocurran muchas peticiones, y hallan muchas respuestas posibles, y que el sistema cumpla con los 300ms de tiempo de respueta máximo.

A continuación se presenta el diagrama de secuencia del proceso de evaluación de correctitud de respuesta sobre el cual se desea experimentar. Sobre este flujo se generarán pruebas de carga hasta que el componente de Gestión de evaluaciones (1 instancia) degrade y dejé de cumplir el ASR

```mermaid
sequenceDiagram
    participant cliente as Cliente HTTP
    participant apigw as API Gateway
    participant evaluaciones as Gestión de Evaluaciones
    participant cache as Cache
    participant db as Base de Datos

    cliente ->> apigw: Respuesta a la pregunta
    activate apigw
    apigw ->> evaluaciones: Respuesta a la pregunta
    activate evaluaciones
    evaluaciones -->> cache: Busca la respuesta correcta a la pregunta
    activate cache
    cache -->> evaluaciones: Respuesta correcta
    deactivate cache
    activate db
    evaluaciones -->> db: Busca la respuesta correcta a la pregunta (cuando el cache no la tenga)
    db -->> evaluaciones: Respuesta correcta
    deactivate db
    evaluaciones ->> apigw: Resultado de la evaluación en menos de 300ms
    deactivate evaluaciones
    apigw ->> cliente: Resultado de la evaluación 
    deactivate apigw
```

### Hipótesis

| **Hipótesis de diseño**           |                                                                                                                                                                                                                                                                                                                                                                                                                         |
| --------------------------------- | ------------------------------------------------------------                                                                                                                                                                                                                                                                                                                                                            |
| Punto de sensibilidad             | Capacidad del componente de Gestión de evaluaciones para cumplir con el tiempo de respuesta   |
| Historia de arquitectura asociada | **HA-LAT-001 - Latencia en evaluación de correctitud de una respuesta enviada en examen teórico**<br /> **Como** candidato **cuando** envíe la respuesta a una pregunta del examen teórico **dado que** el módulo de clasificación se encuentra operando normalmente **quiero que** se evalúe la correctitud de la respuesta **para** avanzar con la siguiente pregunta. **Esto debe suceder** en menos de 0.3 segundos |
| Nivel de incertidumbre            | Media                                                                                                                                                                                                                                                                                                                                                                                                                   |

#### Estilos y Tácticas de Arquitectura

| **Estilos de Arquitectura asociados al experimento**                             | **Análisis (Atributos de calidad que favorece y desfavorece)**                                        |
| ------------------------------------------------------------                     | ------------------------------------------------------------                                          |
| Componente y Conector: (SOA) Arquitectura orientada a servicios (microservicios) | Favorece: Disponibilidad y Escalabilidad<br />Desfavorece:  Rendimiento y Facilidad de mantenimiento. |



| **Tácticas de Arquitectura asociadas al experimento** | **Descripción**                                                                                                                                                                                                                  |
| ----------------------------------------------------- | ------------------------------------------------------------                                                                                                                                                                     |
| Mantenimiento de múltiples copias de computación      | El hecho que el sistema de gestión de evaluaciones sea escalado horizontalmente, permite que existan múltiples instancias de cada componente, por lo cual se pueden soportar muchos request y cumplir con el tiempo de respuetas |
| Mantenimiento de múltiples copias de datos (cache)    | Al tener un cache con las respuestas de las preguntas se puede reducir el tiempo de respuesta de la evaluación de correctitud de una respuesta que ya antes se ha revisado.                                                      |

### Componentes y conectores

| **Listado de componentes involucrados en el experimento** |                                                                                                                 |                                   |
| --------------------------------------------------------- | ---------------------------------------                                                                         | -----------------------           |
| **Componente**                                            | **Propósito y comportamiento esperado**                                                                         | **Tecnología asociada**           |
| API Gateway                                               | Balancea a Gestión de Evaluaciones                                                                              | Python, FastAPI, HTTP, SQLAlchemy |
| Gestión de Evaluaciones                                   | Evaluar correctitud, se espera que lo haga en menos de 300ms                                                    | Python, FastAPI, HTTP, SQLAlchemy |
| Base de Datos                                             | Entregar información que dice si la respuesta es correcta, se espera que lo haga rápidamente                    | PostgresSQL                       |
| Cache                                                     | Cache de las respuetas usadas frecuentemente, se espera que lo haga más rápido que la base de datos             | Redis                             |
| Cliente HTTP                                              | Enviar HTTP Request con respuestas de preguntas, se espera que haga muchas y se mantengan los 300ms de respueta | Locust                            |

| **Listado de conectores involucrados en el experimento** |                                                                                                             |                                 |
| -------------------------------------------------------- | ---------------------------------------                                                                     | -----------------------         |
| **Componente**                                           | **Propósito y comportamiento esperado**                                                                     | **Tecnología asociada**         |
| API Gateway - Base de Datos                              | Balancear la carga entre el cliente y gestión de evaluaciones                                               | Traefik                         |
| Gestión de Evaluaciones - Base de Datos                  | Que los query de gestión de evaluaciones sean rápidamente respondidos por PostgresSQL                       | Python, SQLAlchemy, PostgresSQL |
| Cliente HTTP - Gestión de evaluaciones                   | Que se reciban las respuetas a las preguntas y se responda con la evaluación de correctitud muy rápidamente | HTTP, FastAPI, Locust           |
| Gestión de Evaluaciones - Cache                          | Que las respuestas del cache sean más rápidas que la DB y por tanto valga la pena su uso                    | Redis, Python                   |
|                                                          |                                                                                                             |                                 |

### Tecnologías

| **Tecnologías asociadas al experimento**  | **Justificación**                |
| ----------------------------------------  | -------------------------------  |
| Lenguajes de programación                 | Python                           |
| Plataforma de despliegue                  | Local, Linux Containers, Docker  |
| Bases de datos                            | PostgresSQL                      |
| Interacción con base de datos             | SQLAlchemy                       |
| Cache                                     | Redis                            |
| API Gateway                               | Traefik                          |
| Herramienta para evaluar performance HTTP | Locust                           |
| Herramientas de análisis                  | Google Sheets, Jupyter Notebook  |
| Librerías                                 | Locust, SQLAlchemy, Redis, Faker |
| Frameworks de desarrollo                  | Fast API                         |

### Distribución de actividades por integrante

| Integrante | Tareas a realizar | Esfuerzo Estimado |
| ---------- | ----------------- | ----------------- |
|            | Creación del microservicio de prueba |  | 
|            | Creación y configuración de ECS |  | 
|            | Configuración de la base de datos PostgreSQL |  | 
|            | Configuración de AWS ElasticCache |  | 
|            | Configuración de caché local |  | 
|            | Configuración del microservicio para obtención de datos al ejecutar el experimento. |  | 
|            | Ejecución del experimento y Análisis de resultados |  | 
