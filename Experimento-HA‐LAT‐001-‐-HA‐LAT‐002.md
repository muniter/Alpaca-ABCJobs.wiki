# Diseño de Experimento

### General

| **Titulo del experimento**             | **Validación de tiempos de acceso a datos mediante diferentes tipos de caché** |
| -------------------------------------- | ------------------------------------------------------------ |
| Propósito del experimento              | Validar los tiempos de acceso a datos obtenidos mediante el uso de AWS ElasticCache y compararlos con los tiempos obtenidos utilizando un caché tradicional en memoria, para así determinar la mejor opción para optimizar el rendimiento durante la operación normal del sistema. |
| Resultados esperados                   | Estadísticas que permitan realizar la comparación de rendimiento, y faciliten la decisión del caché a implementar. |
| Recursos requeridos                    | Python, FastAPI, AWS ElasticCache, AWS ECS, Jmeter (o equivalente). |
| Elementos de arquitectura involucrados | HA (prioritaria): Evaluación de correctitud durante el examen teórico en menos de 0.3 segundos. HA: Recálculo de preguntas del examen teórico en menos de 0.5 segundos. Elementos de Arquitectura: Componente GestionEvaluaciones, Base de Datos, Caché. Todos visibles en los diagramas de componentes y despliegue. Punto de sensibilidad: Localización del caché como copia de datos en busca del favorecimiento de baja latencia. |
| Esfuerzo estimado                      | 18 Horas                                                     |

### Hipótesis

| **Hipótesis de diseño**           |                                                              |
| --------------------------------- | ------------------------------------------------------------ |
| Punto de sensibilidad             | Localización del caché como copia de datos estáticos en busca del favorecimiento de baja latencia al ser menor el tiempo de acceso a datos en caché en comparación del tiempo de acceso a base de datos. |
| Historia de arquitectura asociada | **HA-LAT-001 - Evaluación de correctitud durante el examen teórico en menos de 0.3 segundos<br />** **Como** candidato **cuando** envíe la respuesta a una pregunta del examen teórico **dado que** el módulo de clasificación se encuentra operando normalmente **quiero que** se evalúe la correctitud de la respuesta **para** avanzar con la siguiente pregunta. **Esto debe suceder** en menos de 0.3 segundos <br />
**HA-LAT-002 - Recálculo de preguntas del examen teórico en menos de 0.5 segundos<br />** **Como** sistema **cuando** termine de evaluar una respuesta **dado que** el módulo de clasificación se encuentra operando normalmente **quiero que** recalcule la siguiente pregunta de acuerdo al nivel de adaptación requerido **para** enviar al solicitante la siguiente pregunta que debe responder. **Esto debe suceder** en menos de 0.5 segundos 
|
| Nivel de incertidumbre            | Media; Aunque creemos que el tiempo de acceso será menor mediante el caché local, no estamos seguros de si la diferencia es crítica y puede afectar el cumplimiento del ASR asociado.|

#### Estilos y Tácticas de Arquitectura

| **Estilos de Arquitectura asociados al experimento**         | **Análisis (Atributos de calidad que favorece y desfavorece)** |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| Componente y Conector: (SOA) Arquitectura orientada a servicios (micro servicios) | Favorece: Escalabilidad y Disponibilidad <br />Desfavorece:  Buildability (facilidad de construcción), Facilidad de mantenimiento, y Latencia. |

| **Tácticas de Arquitectura asociadas al experimento**         | **Descripción** |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| Gestión de recursos - Mantenimiento de múltiples copias de datos | Dado que la información relacionada a la correctitud y nivel de dificultad de las preguntas y respuestas de las pruebas técnicas es información poco propensa a cambiar, y su tiempo de acceso es de alto impacto para el cumplimiento de las historias de arquitectura, la consideramos clara candidata a ser mantenida en caché; de esta forma, se mejora el tiempo
promedio de respuesta, ya que el tiempo de acceso es significativamente menor en comparación a la base de datos relacional de la aplicación. |

### Componentes y conectores

| **Listado de componentes involucrados en el experimento** |                                         |                         |
| --------------------------------------------------------- | --------------------------------------- | ----------------------- |
| **Microservicio**                                         | **Propósito y comportamiento esperado** | **Tecnología asociada** |
| GestionEvaluaciones                                       | Se encarga de la realización de los exámenes técnicos, se espera que evalúe la correctitud de una respuesta y recalcule la próxima pregunta según el nivel de dificultad dentro del tiempo límite mediante la utilización del caché. | Python, FastAPI         |
|                                                           |                                         |                         |
|                                                           |                                         |                         |
|                                                           |                                         |                         |

| **Listado de conectores involucrados en el experimento** |                                         |                         |
| -------------------------------------------------------- | --------------------------------------- | ----------------------- |
| **Conector**                                        | **Comportamiento deseado en el experimento** | **Tecnología asociada** |
| Entre el microservicio y la base de datos.               | Obtención de los datos cuando éstos no son encontrados en caché (ya sea interno o externo) | TPC/IP, Python, PostgreSQL, AWS ElasticCache, AWS ECS |
| Entre el microservicio y AWS ElasticCache                | Obtención de los datos almacenada en el caché de AWS ElasticCache | TPC/IP, Python, AWS ElasticCache, AWS ECS |
|                                                          |                                         |                         |
|                                                          |                                         |                         |

### Tecnologías

| **Tecnologías asociadas al experimento** | **Justificación**               |
| ---------------------------------------- | ------------------------------- |
| Lenguajes de programación                | Python                          |
| Plataforma de despliegue                 | AWS ElasticCache, AWS ECS |
| Bases de datos                           | PostgreSQL |
| Herramientas de análisis                 | Google Sheets, Jupyter Notebook |
| Librerías                                | FastAPI                 |
| Frameworks de desarrollo                 | FastAPI                        |

### Distribución de actividades por integrante

| Integrante | Tareas a realizar | Esfuerzo Estimado |
| ---------- | ----------------- | ----------------- |
|            | Creación del microservicio de prueba | 2 | 
|            | Creación y configuración de ECS | 3 | 
|            | Configuración de la base de datos PostgreSQL | 2 | 
|            | Configuración de AWS ElasticCache | 4 | 
|            | Configuración de caché local | 2 | 
|            | Configuración del microservicio para obtención de datos al ejecutar el experimento. | 1 | 
|            | Ejecución del experimento y Análisis de resultados | 4 | 