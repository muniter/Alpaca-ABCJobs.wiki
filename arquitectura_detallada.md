# Arquitectura Detallada

Nuestra arquitectura busca favorecer los siguientes atributos de calidad, el orden establece la importancia dentro de nuestro diseño:

1. Disponibilidad
2. Rendimiento
    - Latencia
    - Escalabilidad
3. Seguridad
    - Integridad
    - Confidencialidad
4. Modificabilidad
5. Interoperabiidad

## Explicación breve de componentes

#### GestiónUsuarios
Se encarga tanto de la creación/modificación/eliminación de usuarios, como de las tareas relacionadas a la autenticación y autorización del sistema.

#### GestiónCandidatos
Este microservicio está pensado para gestionar toda la información y tareas directamente relacionadas al perfil del candidato en ABC Jobs.

#### GestiónEmpresas
Este microservicio está pensado para gestionar toda la información y tareas directamente relacionadas al perfil las empresas cliente en ABC Jobs.

#### GestiónProyectos
Este microservicio está pensado para gestionar toda la información y tareas relacionadas a los proyectos creados por las empresas cliente, y los equipos asignados a éstos.

#### GestiónEvaluaciones
Dentro de este microservicio se planea agrupar todo lo relacionado a las evaluaciones que se realizan a los candidatos; desde las evaluaciones técnicas y psicológicas de clasificación, pasando por la gestión de las pruebas grupales en nube, hasta la recomendación y realización de cursos personalizados para los candidatos.

#### GestiónPagos
Se deberá encargar de adjudicar los pagos a cada uno de los candidatos contratados por las empresas cliente. Debe realizar también las conversiones de moneda necesarias, y el cálculo de la cantidad de dinero a pagar.

#### IntegracionExterna
El objetivo del microservicio de integración externa es la comunicación con sistemas legado de la compañía, en especial el sistema contable de la empresa. Este microservicio se comunicará con los servicios legado ya sea mediante HTTP o colas de mensajería según sea necesario para cada sistema legado (no ha sido especificado este dato por el cliente).

# Vista Funcional

## [Modelo de Componentes][componentes]

### Cómo satisface los atributos de calidad ?

**Diagrama de Componentes**

En el siguiente diagrama podemos ver muchas de las estrategias que utilizamos para satisfacer los atributos de calidad.

![image](https://github.com/miso-alejosaur/Alpaca-ABCJobs/assets/9699804/a5872dfc-d9bc-4665-9975-382d3b5853d6)

Principalmente vemos el estilo de arquitectura de **Microservicios** que nos permite tener una aplicación desacoplada, escalable, fácil de modificar, entre otros.

#### 1. Disponibilidad

##### Tácticas:

1. Detección de fallas / Monitor: El componente API Gateway realiza health checks a los microservicios para detectar fallas y redirigir el tráfico a instancias saludables.

1. Detección de fallas / Múltiples instancias: Al tener múltiples instancias de cada procesamiento, si una falla, puede ser reemplazada por la infraestructura y el sistema puede seguir operando con normalidad.

    1. Esta táctica no es solo a nivel de los microservicios, sino en cada componente, base de datos, load balancer, almacenamiento de archivos, etc. Se puede ver con más detalles en el diagrama de componentes.

##### Estilos:

1. C&C / Cliente - Servidor: Los clientes (Web y Móvil) se comunican con el API Gateway, este hace un rol de servidor y de cliente, ya que se comunica con los microservicios; estos a su vez también son cliente y servidor dependiendo de sus relaciones.

    1. La aplicación del patron cliente y servidor es muy importante para la disponibilidad, pues en nuestro sistema debido al protocolo que se usa (HTTP, más detalle en vista de despliegue) una instancia del servidor específico no está acoplado a un cliente.

1. C&C / Arquitectura orientada a Servicios:

    1. Favorece la disponibilidad al estar las funcionalidades divididas en diferentes servicios, la degradación de uno no necesariamente implica la degradación de todos.

#### 2. Rendimiento
#### 2.1 Latencia

##### Tácticas:

1. Mantenimiento de múltiples copias de datos (caché): El componente GestiónEvaluación cuenta con un sistema de cacheo, para así poder verificar la correctitud de las respuestas enviadas durante la presentación de una prueba; y así mismo para realizar el recálculo de dificultad. Esta táctica favorece la latencia en nuestro caso ya que evita realizar una consulta al almacenamiento en base de datos, y a cambio se realiza una consulta al caché que es significativamente más rápida.

2. Reducir la in-dirección: Teniendo en cuenta que los escenarios de calidad priorizados en los cuales se atiende la calidad están relacionados a la presentación de exámenes y pruebas, se reduce al mínimo la cantidad de intermediarios entre el usuario y el microservicio de GestiónEvaluación, encargado de todo lo relacionado a la presentación de pruebas. 

##### Estilos:

1. C&C / Cliente - Servidor: La forma en que el estilo cliente-servidor favorece la latencia se muestra con detalle en la Vista de Despliegue.

#### 2.2 Escalabilidad

##### Tácticas:

1. Mantenimiento de múltiples copias de computación: Dentro de la arquitectura planeada se contempla la capacidad de cada uno de los microservicios de realizar escalamiento horizontal; esto permite que sean creadas tantas instancias de cada uno como sean necesarias, y la carga sea balanceada de manera efectiva entre las n instancias que existan en cualquier instante de tiempo.

##### Estilos:

1. C&C / Publicador - Suscriptor: Como se puede detallar en el diagrama de componentes, entre el microservicio GestionProyectos y GestionPagos, se contempla una cola de mensajería; mediante esta cola se busca que al momento de generar una oleada de solicitudes de pago para todos los recursos asociados a un proyecto, estos mensajes de solicitud sean encolados, y el microservicio de gestión de pagos pueda realizar un escalamiento horizontal, donde cada una de las instancias se suscribe a la cola de mensajería, para así garantizar que todas las solicitudes son procesadas de la manera más rápida posible, según la configuración de escalamiento del microservicio.

#### 3. Seguridad

#### 3.1 Integridad

##### Tácticas:

1. Detectar ataques, dentro de esta táctica nos podemos enfocar en verificar la integridad de los mensajes, mediante el uso de tokens.
2. Resistir ataques, en la subdivisión enfocada en la Separación de entidades podemos manejar fuentes de procesamiento (microservicios).

##### Estilos:

1. C&C / Arquitectura orientada a Servicios: los componentes del sistema son servicios lo que trae muchos beneficios para la seguridad. Debido a que hay isolación en el manejo de los datos entre los diferentes componentes, favoreciendo la integridad de los datos.
2. Comunicación a través de HTTP: El uso de protocolos estándar permite una comunicación segura y confiable.

#### 3.2 Confidencialidad

##### Tácticas:
1. Resistir Ataque, orientado a Autorizar actores, esto para asegurarse de que los actores tengan los permisos y niveles de autorización para acceder a la información de perfil.
##### Estilos:
1. Comunicación a través de HTTP: El uso de protocolos estándar permite una comunicación segura y confiable.

**Nota:** Si bien el uso de un Componente Autorizador favorecería tanto a la Integridad y confidencialidad, su implementación entra en trade-off con un ASR de latencia que se encuentra priorizado en el inicio del backlog.

#### 4. Modificabilidad

##### Tácticas

1. Incrementar Cohesión / Descomposición: Al tener microservicios, cada uno tiene una responsabilidad específica, al ser el dueño de su contexto permite que los cambios del servicio que no rompan su contrato con los demás no afecten el resto del sistema.
2. Reducir Acoplamiento / Encapsulación: Cada microservicio encapsula su lógica, lo que permite que se puedan modificar sin afectar a los demás.

##### Estilos

1. Módulos / Capas: El sistema está dividido en capas, tenemos la persistencia, la lógica en los microservicios, una frontera clara con el API Gateway y la presentación en las aplicaciones web y móvil. Esto favorece de manera importante modificar pues ubica claramente donde pertenece cada operación.
1. C&C / Arquitectura orientada a Servicios: Mencionado anteriormente, los componentes del sistema son servicios lo que trae muchos beneficios para la modificabilidad.

**Diagrama simplificado de (capas)**: Este diagrama presenta como interactúan las capas generales del sistema, *definiendo una capa como un conjunto de componentes que interactúan entre sí para cumplir una función específica*, no como módulos de software.


```mermaid
graph TD
   cliente(Presentación: App Web y Móvil) --> loadb(Load Balancer: Frontera)
   loadb --> logica(Lógica: Microservicios)
   logica --> persistencia(Persistencia: Base de datos)
```

#### 5. Interoperabilidad

##### Tácticas:

1. Uso de intermediario: Para romper las dependencias entre cada microservicio y componentes externos al sistema en diseño, se plantea un microservicio con la responsabilidad única de servir de intermediario entre los microservicios de ABC Jobs, y los sistemas legado existentes previamente en la compañía.

#### Diagrama de secuencia

Para ilustrar un poco más como recorre una petición a través de nuestro sistema, se presenta el siguiente diagrama donde los clientes interactuan con el sistema haciendo una evaluación de un candidato/talento.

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
    evaluaciones -->> db: Busca la respuesta correcta a la pregunta
    db -->> evaluaciones: Respuesta correcta
    deactivate db
    evaluaciones ->> apigw: Resultado de la evaluación
    deactivate evaluaciones
    apigw ->> cliente: Resultado de la evaluación en menos de 300ms
    deactivate apigw
```

Algo importante y que se destaca de nuestro sistema es que todos los componentes que se ven en este diagrama son replicados, hay múltiples copias de computación para cada uno y este es uno de los ejes de nuestro diseño para la escalabilidad y la disponibilidad.

# Vista de Despliegue

## [Diagrama de Despliegue][despliegue]

En este diagrama se pueden ver parte de las tácticas y estilos mencionadas en la vista funcional, sin embargo esta vista permite ilustrar temas que no son posibles de detallar con claridad en la vista funcional.

![image](https://github.com/miso-alejosaur/Alpaca-ABCJobs/assets/9699804/31bc7bba-24ad-4561-8eb6-4963e1640a17)

### Cómo satisface los atributos de calidad ?

#### 1. Disponibilidad

##### Tácticas:

1. Deteción de fallas / Monitor: lo podemos ver que hace parte del load balancer, en este caso el AWS ALB, que realiza health checks a las instancias de los microservicios para detectar fallas y redirigir el tráfico a instancias saludables.

1. Detección de fallas / Múltiples Instancias: 

    1. Cada microservicio es un conjunto de contenedores
    1. Los contenedores están repartidos en dos zonas de disponibilidad diferentes
    1. El runtime o plataforma de despliegue es ECS por lo cual su disponibilidad es garantizada por SLA de AWS, se eliminan riesgos de actualización del runtime, redes, etc.
    1. La base de datos es un servicio de AWS por lo cual su disponibilidad es garantizada por SLA de AWS. Además de esto usamos un cluster con replicación semi-síncrona lo que permite el cambio de master cuando se presennta una falla.
    1. El load balancer es un servicio de AWS por lo cual su disponibilidad es garantizada por SLA de AWS.
    1. El almacenamiento de archivos es un servicio de AWS por lo cual su disponibilidad es garantizada por SLA de AWS.
    1. El servicio de cache es un servicio de AWS por lo cual su disponibilidad es garantizada por SLA de AWS.
    1. El servicio de mensajería es un servicio de AWS por lo cual su disponibilidad es garantizada por SLA de AWS.

##### Estilos:

1. C&C / Cliente - Servidor: Se pueden ver clara las múltiples relaciones cliente servidor:
    - **La importancia de estre patrón radica en:** El uso de protocolos sin estado, como es HTTP es decir si un request de la app móvil llega en una instancia de un microservicio, el siguiente request puede ser respondido por una instancia diferente, por lo cual el reemplazo que es una de las tácticas de disponibilidad es factible y recomendable.
    1. El API Gateway es cliente de los microservicios y servidor de las aplicaciones web y móvil.
    1. Los microservicios son clientes de la base de datos, el servicio de cache, el servicio de mensajería y el servicio de almacenamiento de archivos.
    1. Los microservicios tienen rol de servidor para el API Gateway y cliente para los otros microservicios.

    1. C&C / Arquitectura orientada a Servicios: Mencionado anteriormente, los componentes del sistema son servicios lo que trae muchos beneficios para la disponibilidad.

#### 2. Rendimiento
#### 2.1 Latencia

##### Tácticas:

1. Mantenimiento de múltiples copias de datos (caché): Inicialmente, se plantea que el caché explicado previamente en la vista de despliegue sea manejado mediante un servicio de AWS, aunque esta decisión está sujeto a la experimentación y los resultados obtenidos. 

2. Reducir la in-dirección: Al igual que fue explicado en la vista de componentes, en esta vista se puede ver también cómo el único intermediario entre el cliente y el microservicio de GestiónEvaluación es el api gateway.

##### Estilos:

1. C&C / Arquitectura orientada a Servicios: Muy de la mano con la escalabilidad y la disponibilidad, el estilo orientado a servicios permite que la carga sea distribuida entre varias instancias de un mismo servicio, permitiendo así una distribución óptima de la carga en momentos críticos, lo cual garantiza suficiencia de recursos computacionales para cumplir con los requerimientos de calidad relacionados a la latencia.

#### 2.2 Escalabilidad

##### Tácticas:

1. Mantenimiento de múltiples copias de computación: Como se puede ver en el diagrama de despliegue, cada microservicio es desplegado mediante el servicio de Elastic Container Service de Amazon, el cual cuenta con un balanceador de carga interno, para distribuir la carga de peticiones entrantes entre las instancias escaladas, ya sea que el tráfico sea externo o interno. La siguiente 

##### Estilos:

1. C&C / Cliente - Servidor: Este estilo favorece de forma clara la escalabilidad, ya que al usar un protocolo sin estado (HTTP), todas las peticiones pueden llegar a cualquier instancia del microservicio escalado; esto es perfectamente compatible con la táctica descrita en el anterior punto, ya que sin importar hacia cuál instancia sea redirigida cada petición, ésta será procesada de manera adecuada.

#### 3. Seguridad

#### 3.1 Integridad

##### Tácticas:

1. Resistir Ataques, Cifrar mediante:

    1. ACM para certificados SSL en ALB: Asegura la comunicación entre el cliente y el servidor, cifrando los datos transmitidos, favoreciendo a la integridad.

##### Estilos:

1. C&C / Cliente - Servidor:

    1. La comunicación que es cifrada es la interacción de los clientes (Web y móvil) con el API Gateway, de tal manera que se garantiza la integridad usando certificados confiables emitidos por ACM.

#### 3.2 Confidencialidad

##### Tácticas:

1. Resistir Ataques, en el caso de Separar entidades, se maneja diferentes espacios de ejecución, contenedores que favorecen a confidencialidad.
2. Resistir Ataques, mediante Limitar la exposición, el uso de:
* Una propia VPC limita el acceso solo a los recursos autorizados, proporcionando un ambiente aislado y seguro.

##### Estilos:

1. El uso de microservicios permite una separación de entidades que favorecen la confidencialidad.

#### 4. Modificabilidad

##### Tácticas

1. Incrementar Cohesión / Descomposición: En esta vista podemos ver los microservicios claramente, y también podemos observar que los componentes que soportan como load balancer, cache, archivos, son también servicios apartes, lo que hace favorece la modificación independiente.

2. Reducir Acoplamiento / Encapsulación: Cada microservicio es un contenedor, cada servicio está desplegado en infraestructura aparte, por lo cual el lugar donde se realiza las modificaciones está claramente limitado.

##### Estilos

1. Módulos / Capas: Las capas son visibles, el almacenamiento está desplegado en servicios apartes, la lógica son los microservicos en contenedores que se pueden desplegar de manera independiente, la interfaz gráfica está aparte donde se puede modificar de manera independiente.

2. C&C / Arquitectura orientada a Servicios: Mencionado anteriormente, los componentes del sistema son servicios lo que permite configurar y cambiar cada uno de manera independiente.

#### 5. Interoperabilidad

##### Tácticas:

1. Adhesión a estándares: Con base en la experiencia del equipo de arquitectura, se determinó que los dos protocolos de comunicación más comunes entre sistemas son HTTP y colas de mensajería, por tanto para el microservicio IntegracionExterna se plantea la capacidad de comunicación con sistemas externos mediante estos dos protocolos, adhiriéndose así a los estándares de la industria, los cuales probablemente también son usados por los sistemas legado a los que se busca integrar.

##### Estilos:

1. C&C / cliente-servidor + C&C / Publicador - Suscriptor: El microservicio intermediario podrá comunicarse con las aplicaciones legado ya sea mediante el estilo cliente-servidor o mediante el estilo publicador-suscriptor, que son dos de los principales estilos estándares en la industria, lo cual facilita a futuro la integración con nuevos sistemas, ya que probablemente también se comuniquen mediante alguno de estos dos estilos (o los dos).

# Vista de Información

## [Modelo de datos][entidad-relacion]

### Cómo satisface los atributos de calidad ?

**Diagrama Entidad-Relación**

En el siguiente diagrama podemos ver las estrategias que utilizamos para satisfacer los atributos de calidad desde el punto de vista de la información

![Diagrama_ER drawio](https://github.com/miso-alejosaur/Alpaca-ABCJobs/assets/98927955/70df26ee-040f-4e45-a21d-8a6a331a147d)

#### Estilo: módulo

Modelo de datos: se decide elaborar el modelo entidad-relación con diagramación UML para reflejar la estructura de las entidades de datos y como se relacionan entre si. El modelo refleja las siguientes decisiones de diseño:

- Modelo relacional: enfoque en la integridad referencial
- Aplicación del proceso de normalización: enfoque en la calidad y consistencia de los datos
- Notación UML: para mayor facilidad de lectura, principalmente en la cardinalidad de las relaciones

#### 3. Seguridad

#### 3.1 Integridad

##### Tácticas:

- se aplican técnicas de normalización para garantizar la integridad de los datos en el almacenamiento, evitar datos duplicados, proteger la coherencia de los datos, identificar la dependencia funcional y la integridad referencial a través de las relaciones definidas

#### 3.2 Confidencialidad

##### Tácticas:

- asignación de responsabilidades: el modelo facilita la identificación y clasificación de datos para que posteriormente puedan ser protegidos en su acceso de manera más granular. Esta capacidad facilita la posterior configuración de acceso a datos a personas y sistemas
- modelo de datos: facilita la identificación de datos sensibles para definir el grado de controles adicionales que deben tener

#### 4. Modificabilidad

##### Tácticas

- el modelo facilita la modificación en tiempo de desarrollo al permitir identificar el impacto que un cambio en una entidad genera en otras entidades, reduce la incertidumbre y promueve la visión holística a tener en cuenta en procesos como testing y resolución temprana de fallas

<!-- Links, poner al final son invisibles -->
[componentes]: https://viewer.diagrams.net/?page-id=vUU0g3GaewzG0EPD5WEq&highlight=0000ff&edit=_blank&layers=1&nav=1#Wb!CHHSx1TPF0qLf9H9zh7-DEYzfvZoVS9Nl1LWVCzqvbzVbXAdrR7vT7amSa5r4HWM%2F01KONGRSQY2B54JCY3J5G2M4FQYMXJJJU3
[despliegue]: https://viewer.diagrams.net/?page-id=Ht1M8jgEwFfnCIfOTk4-&highlight=0000ff&edit=_blank&layers=1&nav=1&hide-pages=1#Wb!CHHSx1TPF0qLf9H9zh7-DEYzfvZoVS9Nl1LWVCzqvbzVbXAdrR7vT7amSa5r4HWM%2F01KONGRSTLT35BAZ7EZRE3L6K22LSJ72X3
[entidad-relacion]: https://viewer.diagrams.net/?page-id=wdT04KaRnNhlIr9BDOeB&highlight=0000ff&edit=_blank&layers=1&nav=1&hide-pages=1#Wb!CHHSx1TPF0qLf9H9zh7-DEYzfvZoVS9Nl1LWVCzqvbzVbXAdrR7vT7amSa5r4HWM%2F01KONGRSTKBVBGZU5HLJCLE5ZSYEWMSV43
