# Guía Técnica

## Introducción

El siguiente documento contiene una descripción técnica de la aplicación.

### Arquitectura

La aplicación ABC Jobs sigue una arquitectura basada en microservicios, orientada a optimizar atributos de calidad tales como disponibilidad, rendimiento, seguridad, modificabilidad e interoperabilidad. Se han identificado varios microservicios esenciales como GestiónUsuarios, GestiónCandidatos, GestiónEmpresas, GestiónProyectos, GestiónEvaluaciones, GestiónPagos e IntegracionExterna. Cada microservicio tiene funciones claras, como manejo de usuarios, información de candidatos o comunicación con sistemas legados, para entender más puede consultar la [vista funcional][vista-funcional]

Las tácticas empleadas para abordar los atributos de calidad abarcan estrategias como detección de fallas, reducción de latencia mediante caché, y seguridad a través del uso de tokens y segregación de microservicios. El sistema utiliza protocolos estándar como HTTP y servicios AWS para garantizar la escalabilidad, la disponibilidad y la seguridad. [La vista de despliegue][vista-despliegue] muestra cómo estos componentes se despliegan y comunican, mientras que la vista de información aborda el flujo y la estructura de los datos dentro del sistema.

### Tecnologías

Los siguientes son los framework y el ambiente de desarrollo del proyecto.

##### Frontend

- Lenguaje: Typescript
- Framework web: Angular
- Pruebas: Jasmine testing framework (soporta internacionalización), Playwright (Pruebas de integración e2e)

##### Móvil

- Lenguaje: Kotlin
- Framework: Android Studio
- Pruebas: JUnit (soporta internacionalización)

##### Backend

- Lenguaje: Python
- Framework web: FastAPI
- Pruebas: Pytest (no se necesita internacionalización)

Documentación API:

- [Gestión de usuarios](https://api.abc.muniter.link/usuarios/docs)
- [Gestión de candidatos](https://api.abc.muniter.link/candidatos/docs)
- [Gestión de empresas](https://api.abc.muniter.link/empresas/docs)
- [Gestión de proyectos](https://api.abc.muniter.link/proyectos/docs)
- [Gestión de evaluaciones](https://api.abc.muniter.link/evaluaciones/docs)

##### Datos

- Base de datos: PostgreSQL en RDS

##### Cloud

- AWS: Múltiples servicios, se pueden ver en el [diagrama de despliegue ](./vision_arquitectura#diagrama-de-despliegue)
    - ECS: Contenedores
    - ALB: Balanceador de carga
    - RDS: Base de datos
    - S3: Almacenamiento de archivos
    - SQS: Colas de mensajes
    - SES: Servicio de correo electrónico
    - ECR: Registro de contenedores

##### Tests manuales [resumen aquí](https://github.com/muniter/Alpaca-ABCJobs/wiki/Pruebas-implementadas)
- Web: pruebas realizadas desde navegador Chrome - evidencia en video
- Mobile: pruebas realizadas desde emulador de Android Studio y dispositivos físicos - evidencia en video
- Internacionalización: a través de las funcionalidades implementadas en web y móvil - evidencia en video
- Accesibilidad: extensión Chrome 'DevTools AXE Core' para Web y firebase para Móvil - evidencia en video
- Pruebas de carga: JMeter - evidencia en reporte html

## Guía de desarrollo y despliegue


### Introducción

Esta guía proporciona un conjunto de instrucciones para desarrollar, probar y desplegar la aplicación ABCJobs. Cada módulo (backend, frontend y aplicación móvil) tiene un proceso distinto, así que sigue las secciones relevantes según el componente con el que estés trabajando.

#### Configuración General

Lo primero es tener el repositorio clonado en tu máquina local. Para esto, necesitarás:

- Git

Para clonar el repositorio:

```bash
git clone https://github.com/muniter/Alpaca-ABCJobs.git
cd Alpaca-ABCJobs
```

### Desarrollo backend

El entorno de trabajo local está basado en Docker para facilitar el proceso. Cada microservicio tiene su propio [Dockerfile][Dockerfile] y [docker-compose.yaml][docker-compose] para poder ser levantado localmente.

#### Requisitos

Las siguientes son las dependencias necesarias para poder trabajar localmente (con links a las instrucciones de instalación):

- [Docker](https://docs.docker.com/get-docker/)
- [Python 3.10](https://www.python.org/downloads/)

#### Ejemplo de uso

Eciste un archivo [docker-compose.yaml][docker-compose] general que levanta todos los servicios.

```bash
cd services/
docker-compose up -d
## Probar que el servicio gestión de evaluaciones esté corriendo
curl http://localhost:3000/health
```

Algunas de las acciones comunes:

1. Reiniciar el servicio

```bash
docker-compose restart
```

2. Ver los logs

```bash
docker-compose logs -f
```

3. Detener el servicio

```bash
docker-compose down
```

4. Ejecutar un comando dentro del contenedor

```bash
docker-compose exec gestion-evaluaciones bash
```

5. Ejecutar pytest dentro del contenedor

```bash
docker-compose exec gestion-evaluaciones pytest
```

### Despliegue en producción backend

El despliegue en producción se realiza usando el CDK de AWS. Para esto, se debe tener instalado el CDK de AWS y el AWS CLI.

#### Requisitos

Las siguientes son las dependencias necesarias (con links a las instrucciones de instalación):

- [Node.js](https://nodejs.org/en/download/)
- [npm](https://www.npmjs.com/get-npm)
- [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html)
- [AWS CDK](https://docs.aws.amazon.com/cdk/latest/guide/getting_started.html)

##### Instrucciones de instalación

1. Instalar el AWS CLI

```bash
pip install awscli
```

2. Instalar el AWS CDK

```bash
npm install -g aws-cdk
```

3. Configurar el AWS CLI

```bash
aws configure
```

#### Ejemplo de despliegue de toda la Infraestructura como Código

La fuente se puede ver en [./infra/cdk][infra-cdk]

1. Instalar las dependencias

```bash
cd ./infra/cdk
npm install
```

2. Desplegar la infraestructura

```bash
cdk deploy --all
```

3. Ir a la consola de AWS y verificar que los servicios estén corriendo

4. Una vez desplegado el API será accesible en la URL: [https://api.abc.muniter.link](https://api.abc.muniter.link)

##### Usuarios de acceso

Todos los usuarios fueron generados una vez en la consola de AWS y compartidos a cada uno de los integrantes. La mayoría de procesos deben realizarse completamente con integración continua.

#### Despliegues continuos

Cada servicio tiene su pipeline de despliegue continuo donde se construye el contenedor, se sube a ECR, se corren pruebas unitarias y se despliega en ECS.

Workflows:

- [Gestión de candidatos][workflow-candidatos]
- [Gestión de empresas][workflow-empresas]
- [Gestión de proyectos][workflow-proyectos]
- [Gestión de evaluaciones][workflow-evaluaciones]
- [Gestión de usuarios][workflow-usuarios]

Los resultados del coverage de las pruebas unitarias se pueden ver en [la siguiente página][artifacts]

### Desarrollo frontend

El desarrollo se realiza utilizando angular.

#### Requisitos

- [Node.js](https://nodejs.org/en/download/)

##### Ejemplos de uso

1. Instalar las dependencias

```bash
cd ./web
npm install
```

2. Levantar la app

```bash
# Inglés
npm run start --configuration en
# Español
npm run start --configuration es
```

3. Correr las pruebas

```bash
ng test
```

### Despliegue en producción frontend

Se despliega a un bucket de S3 y se sirve con CloudFront. El proceso está automatizado con el siguiente [pipeline][workflow-web]. Estos recursos se crearon con el proceso de [IAC][infra-cdk].

Una vez desplegado puede ver el sitio web en [https://jobs.abc.muniter.link](https://jobs.abc.muniter.link).

Los resultados del coverage de las pruebas unitarias se pueden ver en [la siguiente página][artifacts], específicamente los siguientes:

- [Frontend](https://abc-jobs-artifacts.s3.amazonaws.com/test_reports/web/index.html)
- [E2E Web](https://abc-jobs-artifacts.s3.amazonaws.com/test_reports/functional_web/index.html), pipeline que ejecuta estas pruebas [aquí](https://github.com/muniter/Alpaca-ABCJobs/blob/master/.github/workflows/functional_web.yaml)

### Desarrollo de la aplicación móvil

El desarrollo de la aplicación móvil se realiza utilizando Android Studio.

#### Requisitos

- [Android Studio](https://developer.android.com/studio)
- [Android SDK](https://developer.android.com/studio##downloads)
- [Kotlin](https://developer.android.com/kotlin/get-started)

##### Ejemplos de uso

1. Abrir el proyecto en Android Studio
2. Instalar las dependencias
3. Correr la aplicación (se puede hacer en un emulador o en un dispositivo físico)

### Despliegue en producción de la aplicación móvil

Para cada versión de la aplicación se genera un APK que se deja como un artefacto en el [pipeline de GitHub Actions][workflow-mobile]. Este APK se puede descargar y se puede instalar en cualquier dispositivo Android.

El APK se puede descargar en [la siguiente página][artifacts], específicamente en [este enlace](https://abc-jobs-artifacts.s3.amazonaws.com/mobile/apk/debug/app-debug.apk).

También el pipeline se corren las pruebas de unidad y se pueden ver el resultado en [la siguiente página][artifacts], específicamente en [este enlace](https://abc-jobs-artifacts.s3.amazonaws.com/test_reports/mobile/index.html). **En estas pruebas solo se revisa el viewmodel y utils.**.


### Otros enlaces

La infraestructura está desplegada en AWS, algunos links de interés:

- [Cluster](https://us-east-1.console.aws.amazon.com/ecs/v2/clusters/abc-cluster/services?region=us-east-1)
- [Load Balancer](https://us-east-1.console.aws.amazon.com/ec2/home?region=us-east-1#LoadBalancer:loadBalancerArn=arn:aws:elasticloadbalancing:us-east-1:428011609647:loadbalancer/app/abc-alb/bbf99062c6cf503f;tab=listeners)
- [Bucket S3 (Build Web)](https://s3.console.aws.amazon.com/s3/buckets/abc-jobs-web?region=us-east-1&tab=objects)
- [CloudFront](https://us-east-1.console.aws.amazon.com/cloudfront/v4/home?region=us-east-1#/distributions/E3TQ75W44SV303)
- [Bucket S3 (Artifacts)](https://s3.console.aws.amazon.com/s3/buckets/abc-jobs-artifacts?region=us-east-1&tab=objects)

### Conclusión

Siguiendo esta guía, deberías poder trabajar eficientemente en cualquier componente de ABCJobs. Si encuentras algún problema o consideras que falta algún detalle en esta guía, no dudes en informarlo o enriquecer el documento.

[Dockerfile]: https://github.com/muniter/Alpaca-ABCJobs/tree/master/services/gestion-evaluaciones/Dockerfile
[docker-compose]: https://github.com/muniter/Alpaca-ABCJobs/tree/master/services/docker-compose.yaml
[infra-cdk]: https://github.com/muniter/Alpaca-ABCJobs/tree/master/infra/cdk
[workflow-candidatos]: https://github.com/muniter/Alpaca-ABCJobs/tree/master/.github/workflows/gestion_candidatos.yaml
[workflow-empresas]: https://github.com/muniter/Alpaca-ABCJobs/tree/master/.github/workflows/gestion_empresas.yaml
[workflow-proyectos]: https://github.com/muniter/Alpaca-ABCJobs/tree/master/.github/workflows/gestion_proyectos.yaml
[workflow-evaluaciones]: https://github.com/muniter/Alpaca-ABCJobs/tree/master/.github/workflows/gestion_evaluaciones.yaml
[workflow-usuarios]: https://github.com/muniter/Alpaca-ABCJobs/tree/master/.github/workflows/gestion_usuarios.yaml
[workflow-web]: https://github.com/muniter/Alpaca-ABCJobs/tree/master/.github/workflows/web.yaml
[workflow-mobile]: https://github.com/muniter/Alpaca-ABCJobs/tree/master/.github/workflows/mobile.yaml
[artifacts]: https://abc-jobs-artifacts.s3.amazonaws.com/index.html
[vista-despliegue]: https://github.com/muniter/Alpaca-ABCJobs/wiki/arquitectura_detallada#vista-de-despliegue
[vista-funcional]: https://github.com/muniter/Alpaca-ABCJobs/wiki/arquitectura_detallada#vista-funcional
[arquitectura-detallada]: https://github.com/muniter/Alpaca-ABCJobs/wiki/arquitectura_detallada
