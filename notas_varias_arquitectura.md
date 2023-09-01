## Notas Generales de cada atributo

### Disponibilidad:
- **Microservicios**: Al descomponer la aplicación en microservicios, cada uno puede ser desplegado, escalado y mantenido de forma independiente. Si un servicio falla, no necesariamente provoca el fallo de toda la aplicación.
- **ECS Fargate en dos Availability Zones (AZs)**: Asegura que si una AZ enfrenta interrupciones, la otra puede seguir funcionando.
- **AWS RDS Cluster con dos AZs**: Aumenta la disponibilidad de la base de datos al tener redundancia entre zonas.
- **ALB con Health checks**: Identifica instancias no saludables y las retira del tráfico, asegurando que los usuarios no sean dirigidos a instancias defectuosas.
  
### Integridad:
- **Microservicios**: Al aislar diferentes funcionalidades, aseguras que un fallo en un servicio no comprometa la integridad de otros.
- **Comunicación a través de HTTP**: El uso de protocolos estándar permite una comunicación segura y confiable.
- **Comunicación segura dentro del VPC**: Al estar todos los servicios dentro de una VPC, se asegura que la comunicación entre ellos sea segura.

### Modificabilidad:
- **Microservicios**: Facilitan la capacidad de modificar, mejorar o añadir funcionalidades específicas sin afectar a otros servicios.
- **Contenedores en ECS Fargate**: Permiten cambios rápidos, y despliegue independiente de cada servicio.

### Rendimiento:
- **ALB**: Distribuye el tráfico de manera eficiente entre las instancias, lo que optimiza el uso de recursos y mejora el tiempo de respuesta.
- **ElastiCache**: Mejora el rendimiento al almacenar datos de uso frecuente, reduciendo la necesidad de hacer consultas costosas a la base de datos o computación costosa.

### Escalabilidad:
- **Microservicios en ECS Fargate**: Facilitan la escalabilidad horizontal, permitiendo desplegar más instancias de un servicio específico cuando sea necesario.
- **RDS Cluster**: Replicas de lectura lo que favorece la escalabilidad de las lecturas. También la presencia de la base en un mismo VPC, región y AZ favorece la latencia.
- **ALB**: Se escala automáticamente de acuerdo con el tráfico.
- **SQS**: Alivia la presión sobre los servicios al poner mensajes en cola, permitiendo procesarlos a la velocidad adecuada y escalar según la demanda.

### Confidencialidad:
- **Todos los servicios en una VPC**: Limita el acceso solo a los recursos autorizados, proporcionando un ambiente aislado y seguro.
- **ACM para certificados SSL en ALB**: Asegura la comunicación entre el cliente y el servidor, cifrando los datos transmitidos.
- **AWS SES**: Al gestionar correos, AWS SES tiene políticas y medidas de seguridad para asegurar la Confidencialidad del envío.

[componentes]: https://viewer.diagrams.net/?page-id=vUU0g3GaewzG0EPD5WEq&highlight=0000ff&edit=_blank&layers=1&nav=1#Wb!CHHSx1TPF0qLf9H9zh7-DEYzfvZoVS9Nl1LWVCzqvbzVbXAdrR7vT7amSa5r4HWM%2F01KONGRSQY2B54JCY3J5G2M4FQYMXJJJU3
[despliegue]: https://viewer.diagrams.net/?page-id=Ht1M8jgEwFfnCIfOTk4-&highlight=0000ff&edit=_blank&layers=1&nav=1&hide-pages=1#Wb!CHHSx1TPF0qLf9H9zh7-DEYzfvZoVS9Nl1LWVCzqvbzVbXAdrR7vT7amSa5r4HWM%2F01KONGRSTLT35BAZ7EZRE3L6K22LSJ72X3
