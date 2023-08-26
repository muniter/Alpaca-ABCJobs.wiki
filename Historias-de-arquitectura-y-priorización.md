# Historias de arquitectura

> HA: Historia de arquitectura  
> Backlog de arquitectura priorizado en Jira: [Clic aquí](https://alpacateam.atlassian.net/jira/software/projects/ABCJOBS/boards/1/backlog?epics=visible&issueType=10012)

## Desempeño - Escalabilidad (ESC)

### HA-ESC-001
 
**Como** candidato **cuando** solicite iniciar un examen teórico **dado que** el módulo de clasificación se encuentra operando en alta demanda **quiero que** pueda iniciar el examen satisfactoriamente **para** evidenciar los conocimientos técnicos que afirmo tener. **Esto debe suceder** pasando de procesar 30 usuarios por minuto a 100 usuarios por minuto hasta por 60 minutos

### HA-ESC-002

**Como** administrador del sistema **cuando** realice el pago a fin de mes **dado que** el sistema se encuentra operando normalmente **quiero que** se acrediten los pagos **para** cumplir con mis obligaciones contractuales acordadas. **Esto debe suceder** pasando de atender los pagos de 50 empresas por minuto hasta 200 empresas contratantes pro minuto hasta por 60 minutos

## Desempeño - Latencia (LAT)

### HA-LAT-001

**Como** candidato **cuando** envíe la respuesta a una pregunta del examen teórico **dado que** el módulo de clasificación se encuentra operando normalmente **quiero que** se evalúe la correctitud de la respuesta **para** avanzar con la siguiente pregunta. **Esto debe suceder** en menos de 0.3 segundos

### HA-LAT-002
 
**Como** sistema **cuando** termine de evaluar una respuesta **dado que** el módulo de clasificación se encuentra operando normalmente **quiero que** recalcule la siguiente pregunta de acuerdo al nivel de adaptación requerido **para** enviar al solicitante la siguiente pregunta que debe responder. **Esto debe suceder** en menos de 0.5 segundos

## Seguridad - Disponibilidad (DIS)

### HA-DIS-001
 
**Como** usuario **cuando** intento acceder al sistema de pruebas **dado que** el sistema se encuentra operando normalmente **quiero que** me permita el ingreso satisfactoriamente **para** presentar las pruebas requeridas. **Esto debe suceder** el 100% de las veces

### HA-DIS-002

**Como** sistema de monitoreo **cuando** detecto indisponibilidad **dado que** el sistema se encuentra en estado de degradación **quiero que** se informe al administrador del sistema u operador(es) encargado(s) **para** supervisar e inicar acciones de reestablecimiento del sistema. **Esto debe suceder** en menos de un minuto

### HA-DIS-003
 
**Como** sistema de monitoreo **cuando** detecto indisponibilidad **dado que** el sistema se encuentra en estado de degradación **quiero que** se inicie una recuperación automática del sistema al estado normal **para** habilitar los servicios lo más pronto posible. **Esto debe suceder** en menos de 10 minutos

### HA-DIS-004
 
**Como** sistema de monitoreo **cuando** la creación automática de infraestructura, depósitos de código y permisos para una prueba técnica falla **dado que** el módulo de selección se encuentra operando normalmente **quiero que** se notifique al administrador del sistema u operador(es) encargado(s) **para** revisar la disponibilidad de los servicios de nube requeridos y los procesos que generan el aprovisionamiento. **Esto debe suceder** el 100% de las veces

### HA-DIS-005
 
**Como** sistema de monitoreo **cuando** el emparejamiento de candidatos a un perfil solicitado tenga falla de tipo crash **dado que** el motor de emparejamiento se encuentra operando normalmente **quiero que** se notifique al administrador del sistema u operador(es) encargado(s) **para** revisar el funcionamiento del motor de emparejamiento y sus procesos asociados. **Esto debe suceder** el 100% de las veces

## Seguridad - Confidencialidad (CON)

### HA-CON-001
 
**Como** usuario **cuando** almaceno en el sistema la información de mi perfil **dado que** el sistema se encuentra operando normalmente **quiero que** solo personas autorizadas pueden ver mi información de perfil **para** respetar mi privacidad. **Esto debe suceder** el 100% de las veces

### HA-CON-002

**Como** usuario **cuando** finalice evaluaciones técnicas y/o psicológicas **dado que** el sistema se encuentra operando normalmente **quiero que** solo los usuarios autorizados tengan acceso a los resultados de mis evaluaciones **para** respetar mi privacidad. **Esto debe suceder** el 100% de las veces

### HA-CON-003
 
**Como** empresa **cuando** almaceno el equipo de trabajo de un proyecto **dado que** módulo de equipos de trabajo se encuentra operando con normalidad **quiero que** solo los usuarios autorizados tengan acceso a ver los datos del equipo de trabajo del proyecto **para** mantener la privacidad de gestión de mis equipos de trabajo. **Esto debe suceder** el 100% de las veces

## Seguridad - Integridad (INT)

### HA-INT-001

**Como** usuario **cuando** envíe una respuesta a una pregunta de la prueba técnica **dado que** el sistema se encuentra operando con normalidad **quiero que** se mantengan los datos sin modificación durante el envío **para** asegurar que sea evaluada de manera correcta. **Esto debe suceder** el 100% de las veces

### HA-INT-002
 
**Como** usuario **cuando** envíe una respuesta a una pregunta de la prueba de personalidad **dado que** el sistema se encuentra operando con normalidad **quiero que** se mantengan los datos sin modificación durante el envío **para** asegurar que sea evaluada de manera correcta. **Esto debe suceder** el 100% de las veces

### HA-INT-003
 
**Como** herramienta de analítica **cuando** envíe el resultado de una evaluación práctica completa (compuesta por la prueba técnica, examen psicológico, entrevista y ensayo) **dado que** el sistema se encuentra operando con normalidad **quiero que** los datos de características de personalidad del candidato sean recibidos sin modificaciones durante el proceso de comunicación **para** que sea integrado satisfactoriamente al proceso de selección. **Esto debe suceder** el 100% de las veces

### HA-INT-004

**Como** sistema **cuando** envíe información del candidato al sistema contable **dado que** módulo de integración se encuentra operando con normalidad **quiero que** los datos enviados se mantengan sin modificación durante el proceso de comunicación **para** sincronizar satisfactoriamente la información contable. **Esto debe suceder** el 100% de las veces

### HA-INT-005
 
**Como** empresa **cuando** registre la evaluación de desempeño de un recurso **dado que** el sistema se encuentra operando con normalidad **quiero que** se registren logs de quién, cuando, y desde que canal (web o móvil) se realizó el registro **para** mantener un histórico que soporte procesos de trazabilidad y auditoría. **Esto debe suceder** el 100% de las veces

### HA-INT-006
 
**Como** usuario **cuando** ingrese al sistema **dado que** sistema se encuentra operando con normalidad **quiero que** existan mecanismos que garanticen que solo yo puedo ingresar con mis datos de acceso **para** evitar ser suplantado. **Esto debe suceder** el 100% de las veces

## Facilidad de modificación (MOD)

### HA-MOD-001
 
**Como** funcionario de ABC **cuando** intente añadir una nueva prueba técnica al sistema **dado que** el sistema se encuentra operando con normalidad **quiero que** la nueva prueba técnica se añada satisfactoriamente **para** que pueda ser usada por los candidatos. **Esto debe suceder** en menos de una hora, sin efectos secundarios

### HA-MOD-002

**Como** funcionario de ABC **cuando** intente modificar el algoritmo de clasificación de candidatos **dado que** el sistema se encuentra operando con normalidad **quiero que** el cambio de algoritmo se realice satisfactoriamente **para** que entre en funcionamiento dentro del proceso de clasificación de candidatos. **Esto debe suceder** en menos de dos horas, sin efectos secundarios

## Interoperabilidad (IOP)

### HA-IOP-001

**Como** módulo de integración **cuando** envíe información de un candidato contratado al sistema contable **dado que** el sistema contable actual se encuentra operando con normalidad **quiero que** reciba la información necesaria de manera completa y correcta **para** sincronizar el sistema con sistemas legados. **Esto debe suceder** el 100% de las veces 

### HA-IOP-002
 
**Como** módulo de integración **cuando** envíe información de un candidato contratado al sistema de gestión de contratos **dado que** el sistema de gestión de contratos actual se encuentra operando con normalidad **quiero que** reciba la información necesaria de manera completa y correcta **para** sincronizar el sistema con sistemas legados. **Esto debe suceder** el 100% de las veces 

## Usabilidad (USA)

### HA-USA-001

**Como** usuario **cuando** seleccione un idioma de mi preferencia **dado que** el portal web se encuentra operando con normalidad **quiero que** cambie el contenido de las etiquetas de la aplicación web al idioma seleccionado **para** tener una mejor experiencia de usuario. **Esto debe suceder** en el 100% de las etiquetas 

### HA-USA-002

**Como** usuario **cuando** seleccione un idioma de mi preferencia **dado que** la aplicación móvil se encuentra operando con normalidad **quiero que** cambie el contenido de las etiquetas de la aplicación móvil al idioma seleccionado **para** tener una mejor experiencia de usuario. **Esto debe suceder** en el 100% de las etiquetas 

# Priorización de historias de arquitectura en Jira

## Historias de arquitectura priorizadas en Jira

![HAs_priorizadas_Jira](https://github.com/miso-alejosaur/Alpaca-ABCJobs/assets/98927955/0461ed75-29a2-4780-9a3a-62dbcfa623af)

> Ver más grande: clic derecho / abrir imagen en nuevo tab 

## Historias de arquitectura que guían el diseño

![HAs_orientadoras_Jira](https://github.com/miso-alejosaur/Alpaca-ABCJobs/assets/98927955/99e5e4c4-eaec-4012-93a0-355a7cac2663)

> Ver más grande: clic derecho / abrir imagen en nuevo tab 
