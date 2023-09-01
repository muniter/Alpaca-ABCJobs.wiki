# Arquitectura Detallada

Nuestra arquitectura busca favorecer los siguientes atributos de calidad, el orden establece la importancia dentro de nuestro diseño:

1. Disponibilidad
2. Rendimiento
    - Latencia
3. Seguridad
    - Integridad
4. Modificabilidad

## Vista Funcional

### [Modelo de Componentes](componentes)

#### Cómo satisface los atributos de calidad ?

En el siguiente diagrama podemos ver muchas de las estrategias que utilizamos para satisfacer los atributos de calidad.

Principalmente vemos el estilo de arquitectura de **Microservicios** que nos permite tener una aplicación desacoplada, escalable, fácil de modificar, entre otros.

##### 1. Disponibilidad

###### Tácticas:

1. Detección de fallas / Monitor: El componente API Gateway realiza health checks a los microservicios para detectar fallas y redirigir el tráfico a instancias saludables.

1. Detección de fallas / Múltiples instancias: Al tener múltiples instancias de cada procesamiento, si una falla, puede ser reemplazada por la infraestructura y el sistema puede seguir operando con normalidad.

    1. Esta táctica no es solo a nivel de los microservicios, sino en cada componente, base de datos, load balancer, almacenamiento de archivos, etc. Se puede ver con más detalles en el diagrama de componentes.

###### Patrones:

1. C&C / Cliente - Servidor: Los clientes (Web y Móvil) se comunican con el API Gateway, este hace un rol de servidor y de cliente, ya que se comunica con los microservicios; estos a su vez también son cliente y servidor dependiendo de sus relaciones.

    1. La aplicación del patron cliente y servidor es muy importante para la disponibilidad, pues en nuestro sistema debido al protocolo que se usa (HTTP, más detalle en vista de despliegue).

    1. C&C / Arquitectura orientada a Servicios: Mencionado anteriormente, los componentes del sistema son servicios lo que trae muchos beneficios para la disponibilidad.

**Diagrama de Componentes**

![image](https://github.com/miso-alejosaur/Alpaca-ABCJobs/assets/9699804/a5872dfc-d9bc-4665-9975-382d3b5853d6)

##### 2. Modificabilidad

###### Tácticas

1. Incrementar Cohesión / Descomposición: Al tener microservicios, cada uno tiene una responsabilidad específica, al ser el dueño de su contexto permite que los cambios del servicio que no rompan su contrato con los demás no afecten el resto del sistema.
2. Reducir Acoplamiento / Encapsulación: Cada microservicio encapsula su lógica, lo que permite que se puedan modificar sin afectar a los demás.

###### Patrones

1. Módulos / Capas: El sistema está dividido en capas, tenemos la persistencia, la lógica en los microservicios, una frontera clara con el API Gateway y la presentación en las aplicaciones web y móvil. Esto favorece de manera importante modificar pues ubica claramente donde pertenece cada operación.
1. C&C / Arquitectura orientada a Servicios: Mencionado anteriormente, los componentes del sistema son servicios lo que trae muchos beneficios para la modificabilidad.

**Diagrama simplificado de (capas)**: Este diagrama presenta como interactúan las capas generales del sistema, *definiendo una capa como un conjunto de componentes que interactúan entre sí para cumplir una función específica*, no como módulos de software.

```mermaid
graph TD
   cliente(Presentación: App Web y Móvil) --> logica(Lógica: Microservicios encabezados por Load Balancer)
   logica --> persistencia(Persistencia: Base de datos)
```

## Vista de Despliegue

### [Diagrama de Despliegue][despliegue]

En este diagrama se pueden ver tácticas y patrones mencionadas en la vista funcional, sin embargo esta vista permite ilustrar temas que no son posibles ver en la vista funcional.

#### Cómo satisface los atributos de calidad ?

##### 1. Disponibilidad

###### Tácticas:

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

###### Patrones:

1. C&C / Cliente - Servidor: Se pueden ver clara las múltiples relaciones cliente servidor:
    - **La importancia de estre patrón radica en:** El uso de protocolos sin estado, como es HTTP es decir si un request de la app móvil llega en una instancia de un microservicio, el siguiente request puede ser respondido por una instancia diferente, por lo cual el reemplazo que es una de las tácticas de disponibilidad es factible y recomendable.
    1. El API Gateway es cliente de los microservicios y servidor de las aplicaciones web y móvil.
    1. Los microservicios son clientes de la base de datos, el servicio de cache, el servicio de mensajería y el servicio de almacenamiento de archivos.
    1. Los microservicios tienen rol de servidor para el API Gateway y cliente para los otros microservicios.

    1. C&C / Arquitectura orientada a Servicios: Mencionado anteriormente, los componentes del sistema son servicios lo que trae muchos beneficios para la disponibilidad.

##### 2. Modificabilidad

###### Tácticas

1. Incrementar Cohesión / Descomposición: En esta vista podemos ver los microservicios claramente, y también podemos observar que los componentes que soportan como load balancer, cache, archivos, son también servicios apartes, lo que hace favorece la modificación independiente.

2. Reducir Acoplamiento / Encapsulación: Cada microservicio es un contenedor, cada servicio está desplegado en infraestructura aparte, por lo cual el lugar donde se realiza las modificaciones está claramente limitado.

###### Patrones

1. Módulos / Capas: Las capas son visibles, el almacenamiento está desplegado en servicios apartes, la lógica son los microservicos en contenedores que se pueden desplegar de manera independiente, la interfaz gráfica está aparte donde se puede modificar de manera independiente.

1. C&C / Arquitectura orientada a Servicios: Mencionado anteriormente, los componentes del sistema son servicios lo que permite configurar y cambiar cada uno de manera independiente.

![image](https://github.com/miso-alejosaur/Alpaca-ABCJobs/assets/9699804/31bc7bba-24ad-4561-8eb6-4963e1640a17)




<!-- Links, poner al final son invisibles -->
[componentes]: https://viewer.diagrams.net/?page-id=vUU0g3GaewzG0EPD5WEq&highlight=0000ff&edit=_blank&layers=1&nav=1#Wb!CHHSx1TPF0qLf9H9zh7-DEYzfvZoVS9Nl1LWVCzqvbzVbXAdrR7vT7amSa5r4HWM%2F01KONGRSQY2B54JCY3J5G2M4FQYMXJJJU3
[despliegue]: https://viewer.diagrams.net/?page-id=Ht1M8jgEwFfnCIfOTk4-&highlight=0000ff&edit=_blank&layers=1&nav=1&hide-pages=1#Wb!CHHSx1TPF0qLf9H9zh7-DEYzfvZoVS9Nl1LWVCzqvbzVbXAdrR7vT7amSa5r4HWM%2F01KONGRSTLT35BAZ7EZRE3L6K22LSJ72X3
