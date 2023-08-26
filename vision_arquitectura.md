# Visión de Arquitectura

### Problema a Resolver

Uno de los desafíos más significativos que se busca abordar es la problemática de la "Re-digitación" que existe en la actualidad. Evitarla a máximo ya que esta práctica conlleva a la aparición de errores humanos. Otro punto crucial a considerar es la necesidad de fortalecer el proceso de selección. Actualmente, este proceso no posee la robustez necesaria, por lo que alrededor del 30% de los candidatos contratados enfrentan dificultades para adaptarse eficientemente a los equipos de trabajo, o no cumplen con los requisitos técnicos que demanda el proyecto. 

### Objetivos de los Stakeholders 

#### Directorio ABC

- Procesar e integrar la información suministrada con los demás sistemas de ABC de forma automática. 
- Mejorar la calidad de la información de un recurso técnico, tanto a nivel de sus habilidades y conocimiento en tecnología como a nivel de personalidad, habilidades blandas y conocimientos en idiomas. 
- Generar cuentas de cobro y pagos a las personas sea realizado de la forma más rápida y automática posible 

#### Candidatos

- Tener acceso a las ofertas de trabajo postuladas en el portal web de ABC a través de su cuenta de usuario. 
- Acceder a las capacitaciones y pruebas que le permitan encaminarse en un proceso de selección de personal. 
- Empresas que contratan a profesionales IT 
- Tener la seguridad que los recursos tecnológicos que contraten tienen una probabilidad alta de encajar en el equipo y cuentan con las destrezas y conocimientos necesarios para llevar a cabo los proyectos 
- Tener un portal donde se encuentre centralizada a información tanto de los perfiles que requieren como los candidatos disponibles para cubrir esas vacantes 

#### Riesgos identificados 

- Aplicar filtros iniciales al proceso de selección de personal que pueda sesgar todo el proceso. 
- Indisponibilidad del portal web, por el creciente, permanente y concurrente flujo de procesos al realizar. 
- Acceso no autorizado o suplantación de identidad. 
- Que los procesos no sea lo suficientemente robustos como para lograr los objetivos de los stakeholders 

#### Restricciones de Negocio 

- Una primera versión de la aplicación debe estar finalizada en 16 semanas.
- La arquitectura y diseño base de la solución deberá estar terminados en 8 semanas

#### Restricciones de tecnología

- Despliegue de back-end y front-end en nube
- La app móvil no debe ser una app web responsive

#### Esfuerzo estimado para construir la aplicación

![image](https://github.com/miso-alejosaur/Alpaca-ABCJobs/assets/9699804/408e7ac1-f45e-4676-bb14-895873288305)

### Diagramas (con navegación en draw.io)

NOTA: DEBE AUTORIZAR ONEDRIVE E INICIAR SESIÓN CON CUENTA UNIANDES

1. [Diagrama de Contexto][contexto]
1. [Diagrama de Despliegue][despliegue]
1. [Diagrama de Componentes][componentes]
1. [Modelo del dominio][dominio]

[contexto]: https://viewer.diagrams.net/?page-id=v0Hm-tkJUMqZetcSKkO6&highlight=0000ff&edit=_blank&layers=1&nav=1&hide-pages=1#Wb!CHHSx1TPF0qLf9H9zh7-DEYzfvZoVS9Nl1LWVCzqvbzVbXAdrR7vT7amSa5r4HWM%2F01KONGRSW2TGSSJ2ETC5CIVSNS44QFI257

[despliegue]: https://viewer.diagrams.net/?page-id=Ht1M8jgEwFfnCIfOTk4-&highlight=0000ff&edit=_blank&layers=1&nav=1&hide-pages=1#Wb!CHHSx1TPF0qLf9H9zh7-DEYzfvZoVS9Nl1LWVCzqvbzVbXAdrR7vT7amSa5r4HWM%2F01KONGRSTLT35BAZ7EZRE3L6K22LSJ72X3

[componentes]: https://viewer.diagrams.net/?page-id=vUU0g3GaewzG0EPD5WEq&highlight=0000ff&edit=_blank&layers=1&nav=1#Wb!CHHSx1TPF0qLf9H9zh7-DEYzfvZoVS9Nl1LWVCzqvbzVbXAdrR7vT7amSa5r4HWM%2F01KONGRSQY2B54JCY3J5G2M4FQYMXJJJU3

[dominio]: https://viewer.diagrams.net/?page-id=JaLJs5lWDAIHhbNj-wAW&highlight=0000ff&edit=_blank&layers=1&nav=1&hide-pages=1#Wb!CHHSx1TPF0qLf9H9zh7-DEYzfvZoVS9Nl1LWVCzqvbzVbXAdrR7vT7amSa5r4HWM%2F01KONGRSR7XZIFIKP4YJAJIIU3ZDJG4ELJ

---------------
#### Diagrama de contexto

![Diagrama de contexto drawio](https://github.com/miso-alejosaur/Alpaca-ABCJobs/assets/98927955/d01d8914-d222-4e4e-af45-b81fcd1df4d7)

---------------
#### Diagrama de despliegue

![Diagrama de Despliegue drawio](https://github.com/miso-alejosaur/Alpaca-ABCJobs/assets/9699804/4d7e4801-6e1b-48b5-bf45-e188464f18c4)


---------------
#### Diagrama de componentes

![Diagrama de Componentes-Final drawio](https://github.com/miso-alejosaur/Alpaca-ABCJobs/assets/98927955/2cc7b9f8-2556-4b4e-ac02-e127f244d02f)

---------------
#### Diagrama de dominio

![Proyecto-integrador-1-Dominio drawio](https://github.com/miso-alejosaur/Alpaca-ABCJobs/assets/98927955/97589f3b-6bf9-48d3-a572-11844ec2f108)
