# Diseño de Experimento

## HA-LAT-001 - Latencia en evaluación de correctitud de una respuesta enviada en examen teórico

### General

| **Titulo del experimento**             | Capacidad de componente "Gestor de evaluaciones" para mantener el tiempo de evaluación de correctitud de respuesta  |
| -------------------------------------- | ------------------ |
| Propósito del experimento              | Identificar la métrica y valor asociados al componente donde al incrementar la carga ya no se logre cumplir el requisito de calidad asociado a la evaluación de correctitud de respuesta                   |
| Resultados esperados                   | Valor porcentual de procesamiento del componente "Gestor de evaluaciones" para el cual ya no se cumple el requisito de calidad |
| Recursos requeridos                    | AWS (API Gateway, ECS, Fargate, Elastic Cache, RDS), Linux, Docker, Python, FastAPI, PostgresSQL, Requests         |
| Elementos de arquitectura involucrados | ASR: ABC Jobs debe evaluar la correctitud de una respuesta en menos de 0.3 segundos                            |
| Esfuerzo estimado                      | 23 horas hombre    |

A continuación se presenta el diagrama de secuencia del proceso de evaluación de correctitud de respuesta sobre el cual se desea experimentar. Sobre este flujo se generarán pruebas de carga hasta que el componente de Gestión de evaluaciones (1 instancia) se degrade y dejé de cumplir el ASR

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

| **Hipótesis de diseño**           |                                                   |
| --------------------------------- | ----------------------------------------------    |
| Punto de sensibilidad             | La capacidad del componente de Gestión de evaluaciones para cumplir con el tiempo de respuesta está sujeta a un límite de procesamiento por instancia. Este límite debe hallarse para establecer la política de escalabilidad horizontal       |
| Historia de arquitectura asociada | **HA-LAT-001 - Latencia en evaluación de correctitud de una respuesta enviada en examen teórico**<br /> **Como** candidato **cuando** envíe la respuesta a una pregunta del examen teórico **dado que** el módulo de clasificación se encuentra operando normalmente **quiero que** se evalúe la correctitud de la respuesta **para** avanzar con la siguiente pregunta. **Esto debe suceder** en menos de 0.3 segundos                      |
| Nivel de incertidumbre            | Media. Debemos confirmar que la degradación del tiempo de respuesta tenga relación directa con el porcentaje de procesamiento por instancia, y debemos hallar dicho valor. En caso que no se cumpla, identificar otra métrica como el número de peticiones concurrentes por minuto                                                      |

#### Estilos y Tácticas de Arquitectura

| **Estilos de Arquitectura asociados al experimento**  | **Análisis (Atributos de calidad que favorece y desfavorece)**                                                               |
| ----------------------------------------------------  | ----------------------------- |
| Estilo Componente & Conector / Llamado - Retorno / Cliente - Servidor | Favorece: latencia y escalabilidad <br/>Desfavorece: seguridad y rendimiento                                 |
| Estilo módulo / Capas                                 | Favorece: modificabilidad y portabilidad <br/>Desfavorece: latencia  |
| Estilo módulo / Modelo de datos                       | Favorece: rendimiento y modificabilidad<br/>Desfavorece: interoperabilidad y la facilidad de ser probado        |
| Estilo Asignación / Despliegue                        | Favorece: el análisis del rendimiento, disponibilidad, confiabilidad y seguridad                                               |

| **Tácticas de Arquitectura asociadas al experimento** | **Descripción**               |
| ----------------------------------------------------- | ----------------------------  |
| Táctica de arquitectura para desempeño / manejo de recursos compartidos / múltiples copias de computación                                             | El componente de gestión de evaluaciones escala horizontalmente para que existan múltiples instancias que soporten el incremento de peticiones y se mantenga el tiempo de respuesta esperado por petición     |
| Táctica de arquitectura para desempeño / manejo de recursos compartidos / múltiples copias de datos (cache) | Se usa cache de las respuestas de las preguntas para reducir el tiempo de respuesta de la evaluación de correctitud de una respuesta. De esta manera se espera incrementar la capacidad del componente de gestión de evaluaciones por instancia y cumplir el requisito esperado                                                                                |

### Componentes y conectores

| **Listado de componentes involucrados en el experimento** |             |             |
| --------------------------------------------------------- | ----------- | ----------- |
| **Componente**                                            | **Propósito y comportamiento esperado** | **Tecnología asociada**                                                    |
| Gestión de Evaluaciones                                   | Evaluar correctitud de una respuesta, se espera que lo haga en menos de 300ms en las peticiones iniciales y se degrade su desempeño en porcentajes altos de procesamiento por instancia  | AWS (ECS, Fargate), Linux, Docker, Python, FastAPI                                                                 |
| Base de Datos                                             | Entregar información que dice si la respuesta es correcta, se espera que opere con normalidad | AWS (RDS), PostgresSQL                                                                             |
| Cache                                                     | Cache de las respuestas usadas frecuentemente, se espera que lo haga más rápido que la base de datos | AWS (Elastic cache),  Redis                                                                                   |
| Cliente HTTP                                              | Enviar HTTP Request con respuestas de preguntas de manera concurrente e incremental hasta degradar los 300ms de respuesta  | Locust (testing)                                                                               |

| **Listado de conectores involucrados en el experimento** |            |               |
| -------------------------------------------------------- | ---------- | ------------- |
| **Componente**                                           | **Propósito y comportamiento esperado**   | **Tecnología asociada**                                                  |
| API Gateway y Gestión de evaluaciones                    | Gestionar las peticiones entrantes hacia el componente de Gestión de evaluaciones. Comportamiento normal | AWS, HTTP       |
| Gestión de Evaluaciones - Base de Datos                  | Acceso a los datos persistentes relacionados con preguntas y respuestas. Comportamiento normal | Python, FastAPI, HTTP  |
| Gestión de Evaluaciones - Cache                          | Acceso a los datos de preguntas y respuestas almacenados en memoria cache. Comportamiento normal | Python, FastAPI, Redis |
| Cliente HTTP - Gestión de evaluaciones                   | Generar múltiples peticiones concurrentes en un periodo de tiempo. Comportamiento de incremento de carga de alta demanda                                                    | HTTP, FastAPI, Locust      |

### Tecnologías

| **Tecnologías asociadas al experimento**  | **Justificación**                |
| ----------------------------------------  | -------------------------------  |
| Lenguajes de programación                 | Python                           |
| Plataforma de despliegue                  | Docker, AWS (ECS, Fargate)       |
| Bases de datos                            | AWS RDS - PostgresSQL            |
| Interacción con base de datos             | SQLAlchemy                       |
| Cache                                     | AWS Elastic Cache - Redis        |
| Gateway                                   | AWS API Gateway                  |
| Pruebas de carga                          | Locust                           |
| Herramientas de análisis                  | Google Sheets, Jupyter Notebook  |
| Librerías                                 | Locust, SQLAlchemy, Redis, Faker |
| Frameworks de desarrollo                  | Fast API                         |

### Distribución de actividades por integrante

| Integrante | Tareas a realizar                                            | Esfuerzo est h/h |
| ---------- | ------------------------------------------------------------ | ---------------- |
|            | Configuración de AWS API Gateway                             |                1 |
|            | Configuración de AWS ECS y Fargate                           |                2 |
|            | Configuración de AWS RDS                                     |                2 |
|            | Configuración de AWS Elastic Cache                           |                2 |
|            | Desarrollo de componente Gestor de evaluaciones              |                4 |
|            | Desarrollo y despliegue de base de datos                     |                2 |
|            | Desarrollo de cliente locust                                 |                4 |
|            | Definición de escenarios (entradas, salidas, métricas, ...)  |                2 |
|            | Ejecución del experimento y análisis de resultados           |                4 |
|            |                                                   Total:     |               23 |