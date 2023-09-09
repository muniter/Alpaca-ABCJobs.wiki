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

![image](https://github.com/miso-alejosaur/Alpaca-ABCJobs/assets/9699804/8d504696-60f7-48ed-ba83-a032fa25755b)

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
1. Recuperación de fallas / Preparación y reparación / Redundancia pasiva
    1. El servicio de RDS para PostgreSQL utiliza los mecanismos de replicación nativos de PostgreSQL para mantener las réplicas de lectura actualizadas con los cambios en la base de datos de origen, lo cual ayuda a garantizar la disponibilidad, es una redundancia pasiva debido a solo los miembros activos del grupo procesan el tráfico de entrada.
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

## [Flujo de información][flujo-informacion]

### Cómo satisface los atributos de calidad ?

**Diagrama de flujo de información**

En el siguiente diagrama podemos ver las estrategias que utilizamos para satisfacer los atributos de calidad desde el punto de vista de la información

![Diagrama_ER-Flujo de información drawio](https://github.com/miso-alejosaur/Alpaca-ABCJobs/assets/98927955/6f3269a1-af01-4b99-a7ae-5f3657997cc6)

#### Estilo: módulo

Modelo de datos: se decide elaborar el modelo de flujo de información con diagramación UML para reflejar las entidades y como fluye la información entre ellos. El modelo refleja las siguientes decisiones de diseño:

- 

#### 1. Disponibilidad
##### Tácticas
- 

#### 3. Seguridad

#### 3.1 Integridad

##### Tácticas:

- 

#### 3.2 Confidencialidad

##### Tácticas:

- 

#### 4. Modificabilidad

##### Tácticas

- 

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
#### 1. Disponibilidad
##### Tácticas
- Recuperación de fallas / Preparación y reparación / Redundancia pasiva
    El servicio de RDS para PostgreSQL utiliza los mecanismos de replicación nativos de PostgreSQL para mantener las réplicas de lectura actualizadas con los cambios en la base de datos de origen, lo cual ayuda a garantizar la disponibilidad, es una redundancia pasiva debido a solo los miembros activos del grupo procesan el tráfico de entrada.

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
[despliegue]: https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Diagrama%20de%20Despliegue.drawio#R7V1bd5s4tP41WeucB7MkBBI8Jk7SdqazTqbp9DIvXdjGDi02Lsa5zK8%2FEiDMRWCwwca20kuMuBhJe299e39b0hUazl%2Ff%2Bdby6S9vYrtXKpi8XqHbK1XVNADoL1byFpVAqBlRycx3JnHZpuDR%2Bc%2BOC%2BMbZ2tnYq8yFwae5wbOMls49hYLexxkyizf916yl009N%2FutS2tmFwoex5ZbLP3qTIInXg1sbk68t53ZU%2FzVhkqiE3OLXxzXZPVkTbyXVBG6u0JD3%2FOC6NP8dWi7rPV4u0T33ZecTV7MtxdBnRt04Nybs3HwHnz6iu5mv7%2FcTX4P4s54ttx1XOH4ZYM33gK%2Bt15MbPYQcIVuXp6cwH5cWmN29oV2Oi17CuYuPYL049Rx3aHnen54L5pObTwe0%2FJV4Hu%2F7NSZCTFHgD2wWI24Zs%2B2H9ivqaK4Wu9sb24H%2Fhu9JD47gCqOGzkWMxVo0fHLps9UYsYXPaX6CyIUV9mKJWWWPH%2FTmPRD3J4N2haqXTfuVC1pXDzCOm6tcdVs4%2BrAVFSj2L6qIWpfAIFCOmti3HETG2Nb3MQjQ9f0tuTXALkW1kCheSERNS%2Fmhfs07cPgj5%2BjwduXH9Plv6O%2F%2Fzb%2BfgngwMSFlrQn1DTGhwtvYbN2ebKW7DA2v6x1brIN7vnBkzfzFpb70fOWcTP%2FtIPgLTb21jrwsp1gvzrBt9Tn76nPt6%2Fxc8ODt9TBg%2B07tOq2z8sWtBm%2BpQ%2B%2Bpw82DwqP3tJH%2BUe51sh2b6zxr1lYNy4GE3tqrd2gIB6b8qm3CO6tueOyx7%2B33Wc7cMZWfCKuPzUT0XHxdnsxuWZj2Ka9acm9wzoyfK9VYPn8MUZ0NnVUKpkrb%2B2P7Yq%2BV%2BPBjT5%2BZgcVF%2BrxE5lkVEq6b7tW4DxnB9XWZdbQ2jYHqW7COfMQ98jEWj2Fj4PxwYMVUMlZRD2rgrB7WzESeTMsNBK6yEjgFozE4PXljw94%2BA8afXHsb%2BBf47P5OoCC9sah6E6cZ%2FaFrjNbhCfw7zUDOjdj2gJUr5Jj%2BmkW%2F7bmrPXd4tHK9p8d2kO8MHsDP4pvvA%2B%2FGWdKm77M9ddHev2da62oug6t8ZPNnzTy88%2FOf2NO3FgHU5V3r%2BMvD5gNvOGvEr9Ayo6uR6FZjWUOhC%2FvU8vqeOx6qrmsqyO5jL8EZkV2FMn3xxEvWFHpdhazj%2FaUiYMuGszM8Ecw%2FJnsT1s4gqK0jAAbgChYgNOwCEZgtL8IL5%2Fmwe1X4pnvnr9%2F%2B3M5%2B%2B8DehlApG83GrIX47PIyBohiEDRCiEo6MHEo2u%2FB7f3Hxu3l8WWmVi2MRXCOzw27NG0qs1ixGON%2BHeAxhqh5mAfLDblgZVB5LG0b89p0wWWswhv22rRNxb31lktvZVDYYTH2t912FdfuBmuVIjtkng8SUOlkrbM9ByXqzmFog5t%2B2uwfE0OB2E3XuOwiNY1GMQ9ep30qFAyI8FqH3qMBOBgmS%2Frun7XS%2FYNX%2B2R%2BCVyisFVwA3l8sajQjN1Q49jGvoZaZme%2BN7yM3cJxL7vnvLIR5ksUNCxAoCq6wiaUDNMfjaNe0W%2BsaYp7IShQ4CRoZpGR6Jcw%2BnYuMnzJXUbWGtFPjCPKRq8IIklavXbFzVtX1gcZ0QjdlxW23eLv%2B%2FBc%2BjrpoY5LdObWvYB3nS6ogKV74TkpXfvFxGuK9d06kk7U2scNBuTKkp4wZANPVM6%2BEw8sanIyQrT86zeFYap%2FGg2dyYTN%2BOMAsEoEv6Ixh0Q%2FnSoz1l1po4A1eeCXqak0dQF2qwqmqEBLbEDuCN1rhFSjOBkd8gQYnJsJEgkEjwDJIhrS97xJE1EQUkk2B4SnHvPjtsbLFhfIjkWJFksqNcEf0jRSEcSax4b8BlNG%2FEyAJ9aOxLUYVAHAlPRM%2FVHuqGAYg%2Fohikws6grWMPboj%2Bx%2BhRmRtdRyJ1aLJcOzuHgqoKPnjWhv%2BjgbC3G4YvIAb5M5LcLaCyNA6CYOiEa1ohhEERfpRiCLxPN7J16V5Jajj3PHRE0Jqp20ZfUV21zYreo2iEAQ3OOAhp5C6yj4vgn4ijayFMRV6JGnlW3kCFRKokZsu0iAnNtR4muh381CRRlfNlTDhQ1112NZDXXUBVdTYWK1IJQHjVWBPkLVSr2LzsYP8VtvWRyH76GfkP%2FUu0ZRv90eumQlShsYC0UispIsRAWL6O%2FoOgb8oWiMlIshMXL2BF%2F62yhqIzoxTfO3w0Fd8Pc3fQvHXLWgessqIzy7F9wlU2molJL%2F9yzPr2Z%2BdaEhYpS5%2B6JcQe01LnbFPZbsNy1on7cAn0IiUg%2FEs3JqBdXwo8si%2BwhjFuFjx95QeDNBVpaglhL8pJ4%2BhhHp%2BwrrdUyao6p88reI0G789cZS9RWrJeVpvh2lAn2Ycze54YeRp%2ByV9lRGswPl6KLH6MQW1Bw26UR4Bm53H8yC0pPDMHg3RW%2FAw0RWSmV%2FHSUXNeIZjZT8iGBCN5fjJKPN9jjx9xaWDPb%2F4G61HEdZXNfUBGia6KwXldJRLio0vvnMW9J303nU28ef7cprZfCW5XJ015ibgluJ7luzKeaRinE8V3tw3cszCMphe%2Bfhw%2F0az48VMP3nBywNgzVelewTXXO%2BS%2BOKRaHh9v6asaFdP8wJVCoSUQil2tXgejeVeO5oiUzEsQa1LkS766isUeeTrKvjNy2rMu0VtZb6oJYKktVXTWzTAzKzzdrdj39EL1BuzLSLOnj1O2B1p49ACrI9hfsuz2A8DBJCnL6Qf%2FIkF2mH2hZqEJMpGBBYPjA0w%2BgzH%2Foqn4N9ehgiRG7CG9uqoChE8UwNzmxdbMiDpQSC%2BHRcyQ2iiUZj2zDcOL20Dh6%2B3RcghX9qtaM3J1R%2BVa0naCKzl1nIxcCMUhukIk8iM5852Q%2B3mWA5UTuW0jyAQpUgZHpPbX3cLkir%2BIM4PKnW%2Fb%2F0F2vgk3qg8TLu0IOhE0FZEcoqPIFVI4411PM10u43BpcDvUorz2fQqvGxnt6xa0VjKzVqWJpTQMKX7ZiM4m5OKVMiP2I1pVccyxwRMCcqJYEzLm%2BgYWu6EHgma%2BSwz9%2FT30O0bQgYTO1bI5qmgovyKPrUjXbTjv1I1YNc8sUaHEsuixWnb%2Bes5PCWPX2u%2FMsZcckGOQJExcC5Lk%2BtgTkcZYH49Rpj5E8J8t7apAUAkjKKEEFADNtmEDaDoF9bFDlKlDbXX31QK6%2BrmpFMJ03El17%2B0g0T%2F2MjQRq0UioQM%2BSYydgI5oFd2r5K9JZLsHBIIcADJGnLFp%2BtENPGUlPuVtP%2BREVXeBHZ76kX0tPBp7PlhY%2BTScZUn807yWbqCjTB3aSteM7yUg6ySV9U2PyrUySzpT1KklauyX05FWjJGn6o92YolH3LJOk%2FcmqHfOKQTEGqQmmiItSUdpYy7VEg08rv3K7e8chcNfunZkjck39wK6ddlFZj4mgtpH2CLGWVUTUe89Ok57d8Tw7rAHRYh6HpkG1y10j4UDO3Z2ABk28u7u5xdZUAo9J9c7Fy8OGUL4P7egdfb2EjYZJRy%2FbMLhZHHnHFRMyC5tQOGivCgLQq%2FUPmiufmstHhwCpikY2ybnFNSCPu9YBX5SyX%2F6BaLMYoCCMr%2FrIOGmHcknykx3y%2BwR17ZJg4bSGs3VJuG604ZLoptF%2FJwQL2QXphHThhGAzq8zJUhdHdED4vG%2FpgHQ1bWn4qQiL4rlM9PRws3Iy%2BGTPnFXYqyfphpBiRiaCov0FD%2BqCkDp8RrcuCGk8eFyIC0JELojkmk6Ga5Krbm1fdWvst2RdAcithqkJtuw67IJa5MgzEBVN1a5SsxCTs002Bc3K4cY37Wi1kGQG8HYnk2Pzw%2B%2FKWdLdlzXPkLQ2zzBMPNR77wuSOtFaORz3djjG4Boh0mw4VgmB4Za4lzEcr8SL4e3AJ5pQ4a5FEvgFhI5IIPkponiCFT47KzNCb4o7WPWyxr6oUqv7q9Uyoavu0rbhyjCtqPcgSf1JEsENBaMq1dYFyFvvbinbGrubSaXur1Lf3%2BuqrjZT6gtbynYVJmn8sFmKxg8e%2Fm1r8M6xarqpkMOtTj14ffnjAx7%2Bg0ZfHPsb%2BNf4bL4eZJfL6xV1HVb0W26oC84SYM6LiUd6MR23P2S8kHE2q3N149jDeO0%2Fh20LW4mfbJtwrmqmYiYzPVlLQgMovKC4hNP2BaGyoRhI4qeJwjF5E7MKqKzHBUYUh8keHTJOI%2BxDLnKHD9OIRao6KBc304byCEcwpo%2BHFjMImZhlFjMoS%2BmoI2NQTR6XSBrSoWKUSZrLxsUba%2FxrFtaVW6WJPbXWEeeYsVabciai99bccdlXvLfdZ5uZxJLhsXj7NpmtlvhDSLTas8Ajf%2FH%2BrHgl2PNOzOnWySxNLWT1P9Gz7mkPhdsHhffbvmuvVv9bUGuZWMHdtWS5er5yhzj7NTIHRR41Gu%2B6ctXkhLrTdtUkybmd5GxpQt0A5eIuWMBxYsb7FbU4VdzBCFQjiBptSVuQhYllG9OxSBbw2LBH06qWa2HRCzU%2F8QUXW1RFhsL3Z84sl00No9bdqC6kE1sf1RvtTd%2FOSpYfr4bo6gbNGCpUwYSN49dhHvzYic4s6uKBixnzt6hds43vjyPOcipXV%2FXbU58OljK5txDzRVuRAoAOCDZVFP6fBbdQYQSPgVSsG6YqSLGEWFeAqiNDwzD8v6gLLFcTQQ1hSIAKVUI6U4vjTwEDcgpYyRLpNdZh6SmqwabCM2o4sCFQAdjc%2FAhgDlG4LmXHBTpedJaADEX%2B31nAnEzu%2BnoROHO5wU09iwTrS%2Fzx5VeVuKaj%2Br2zV0xgh9Zi4kyswFv1GcY0kFkOY1TF1NQNismuz6oDxcQ60U2KQgiF5qoAxmgKgRsUA5EQx6gajEEM1s3OZs3COpsHd7wTjtq0By4ExxhN55HsFROMSZt8yE%2FTb0Ax5Bdf3LtoXxhktv27ZzuKNcOrkghggit%2BwE6NBSRY0Yiq53yWhMcniqZTDScm0Q2kweJGWYg694aKMcRINTQdc6HISLquaCZzmUwCqcEwUAtuTyWDJhmri0B5jQPdjJ9K%2F%2BSGxqPQV0JBrrWfhWSvJHsl2SvVrFTqw1NZYoWuQUf3MuYDcXXzHoHXEjdwub984vEeSWs1BgbVKtgrVkv8qiKvVwZ%2FLonU2leET5rTEle%2BTrihrVBQtVpebiRI3C6nmqbDUuI1PQVusupxfG5L3Nxnm8Ejqa1dsc2OGTvHkF6ZsNMxsXXHmpaKHh0Ae0Jt7Suzp81siWt%2FyASdakWUaCbbLiISoSr2Kmmt1mitlgzFebFawn27JKt1rgCvsY%2Bvc4vbPx5LbmsmeSzJY9VU49w%2BWD1hrviDTy64k7Rf36gqrTy6f%2BLxG0lVtRPOSXSu%2F1SVJorKy3DOxVNVDUT4%2FKgq4Y6SBw3uJGopgzvZdqmxgl8%2F0QxkVFUW0PSTnqrYXPHE4Y2kp3bFM7i2uB9deoU7b0k80yI9NV9SV9rqMzXVQF7PkJrS6hAg3aIXo2n7XwZ60UVMQFU4VVJT3VJTzQ3FeVFTuii%2BL6mpcwV3u6wsxtilgo%2BSrO9OhzRUFPEjMFV6jTC3ZKoyZZKpulCmaoC0Kq02IRWDIsQ9Anel11g9oJfRnoFKKluYCFv4KASAXk4AnHi4R7JZ7UR%2F9PrTJo4uzML9IGT059LZrAYifH5sll5n16NO40F68wzQ4uB4jvEgEdVyGviGrSSobeCNkW1B04DJ3nzHZgT0ckbgxAGO5LN2RTT1p04cXXrLl0SSiGa%2F%2BsV81oPvvbG9fFbidzkGWmk8s%2Bec6CtchyTpFq6YTdv%2FMuAKbjobQNJX3dJXzQ3FedFXWBT0l%2FTVuWK5HdYLzIh3j%2BgqXGddXElXSbpK0lVqbtvh%2FtBTuMaKRr0M38Dcxn994qNweQj%2FxMM1ko9qJ3qD68%2BNOLowly%2F1JKM3%2B9XvpPmoBiJ8fnwUrsF6dBvgwc3TPouD4zkGeGosatRPQJNfCDA706pPdBQ%2BzB4Hko46IUBTf7rEsaWXlK9lJAHNfvXjdJQ168uOVvsK6xmSU6QOBdIpdiHNB8eLwC5ExAVURVQlOdUtOdXcUJwXOUUOs0yQJKf6gez2XvavR%2BwUabozoGSnJDt1oexUftm%2F%2FtBT5FS3dciv%2FNcneoqc7eYNkp5qJ5pD6k92OLowy70cJD21nwifHz1Fjr6zA5E7O4jbpcbCRv0ENMXF%2F%2FpESRnlQf0TxzSSktoVxNSfAnF06S1fw0iCmP3qF1NS%2F6zWlu%2F0mpVqIK9nyEoZdbiPTiGL0ThuchmQxWia5y9ZqW5ZqeaG4rxYKRMW5M%2BezGzeIyw27M28heXebUpv%2FAiJcBFNrvnose4Peyi0HHE%2FW%2BvAywqB%2FeoE3%2BLb2efvqc%2B3ryE%2BSg7fUucebJ9CtlCmorIFbYNv6YPv6YPwUTEzwovY46BBzTkvyT8zL6CrwPJ5gRHeNMkeXft%2BOHrFCkRL7sNxrGS84g0eBqWrTEUsOQEf%2Fsou5LPeWL9VCnBto7mfRIkGnwgWsKYVQhR2YhBB42t6AYQhLGnmTnwePtD3%2FfBQE1BF71ICUVhThjYvK7YFu5Y3f3NnMok0xKa1iT3EIiF2mxMzXN9ema05oQOg6FpuHET7ja5vfHQFBxtPhbND9sPcF%2BLnNV8mEOKqReygKtiQCUERiIOgXKT2A75yfsXB6hcleTz%2B%2FVjpBm55925dwx1EHDJwtpFwHvzlMo4Em7gJHRXSWXjj6LMlDDlbQtwuxlGg9BYAuhVqb%2FAxR9sJPBYg7t3xLF9bfCue5WN6e3i2RFAQqBzP6KBaSKmKahk%2FaCNCtAest9RlMdwr%2F2rq2OUGz9iw3JfekZv2DFE8M3YjxdFbtCvTwtkpe2Lww4PtupbNaAtcU2xtGnui6cSeZTue7zTfvUEzSaVBi83NZrAJG40hz4MECNIWK0qK3CdGoOVjBPpVSXzAZaJ6Y41%2FzcJacrA9safWOgJ3GXC%2BKWeQ%2F96aOy57%2FHvbfbaZOF%2BJQ2LF27cZ%2Buo4xc%2F1fMk7zvLHvGRzwe6Gnccf0oZ9%2BTQPbr8Sz3z3%2FP3bn8vZfx%2FQywBy8HT4SIUOnHtzNg7eg09f0d3s95e7yW8K9kq9hbqRCgRKIhVfHoalwQYwoP%2F%2BeRzcWatgUIy%2FMUSe1QZhoDbt6cVF9U3my5MT2I%2FUr2Tf%2BeJby4LSpoQStYauQc6WJZ5g2mXEAmyIW%2FAYxTJQDMivVwM77JmBxXJyVcALRpfUVXm8oaviXegP21tF52e5HrnOeLBajxZsFGT9FfjWdBpOYqDIIPCdcUCbSgUjVr%2BVPV77TsA%2BRqkhve9SlbTTpTCne7ou7FAIkKBHUQs9%2BvxTd%2B%2BNl%2FXNn%2FZyMoVPH1%2F%2FNAZFn6lzj6jWSCd8WYEH07eBruq95cwjGdgVGntCsqaBaIJhudt5R0K5FTFJuU7sZX7fgIBs%2BoihCsKGHSdHCVv0MHMQZWZfLw1DpY71KrFP%2BKblGxNJbme%2F%2Bn2gZ2Y%2BFTlvcfdKL1pY%2FUjt21NgTzuzT1j5GlP4WiN%2FKpXwcrkfYbPU2VJHpvUFVx2k9bVjJE42q09Y%2FTocsZyvL%2Bfry%2Fn61FfDSNHUzVKBMOsK66bCc4QPNn1fqNOnOtltgM2cM4x64gxz8kF6w9IbzilZ%2F73hCvJSusMX5A5fykQ3sRLUiBB36w%2FDxoDjMhxiAa8uPeJjesSXM8%2Fttzv6%2Bex%2B%2B6m6%2Fzf5%2Fefwx%2FLHyq9DJUmPuMce8b12b9w084hvhhDp%2BGI84tXvjUdc0HKBb1eq%2BNyDTRKNjeIqlERABROjse7SQ99j2Gsz9LAK%2FeVNWDbw3f8D
[entidad-relacion]: https://viewer.diagrams.net/?page-id=wdT04KaRnNhlIr9BDOeB&highlight=0000ff&edit=_blank&layers=1&nav=1&hide-pages=1#Wb!CHHSx1TPF0qLf9H9zh7-DEYzfvZoVS9Nl1LWVCzqvbzVbXAdrR7vT7amSa5r4HWM%2F01KONGRSTKBVBGZU5HLJCLE5ZSYEWMSV43
[flujo-informacion]: https://viewer.diagrams.net/?page-id=zxpMTE7uxsuZ6vIM4Ohk&highlight=0000ff&edit=_blank&layers=1&nav=1&page-id=zxpMTE7uxsuZ6vIM4Ohk#Wb!CHHSx1TPF0qLf9H9zh7-DEYzfvZoVS9Nl1LWVCzqvbzVbXAdrR7vT7amSa5r4HWM%2F01KONGRSTKBVBGZU5HLJCLE5ZSYEWMSV43
