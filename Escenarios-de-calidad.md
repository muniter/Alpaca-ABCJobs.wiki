# Escenarios de calidad

## Desempeño - Escalabilidad

| ID                                | EC-ESC-001                                                   | Versión           | 1                   |
| :---                              | :---                                                         | :---              | :---                |
| **Fuente**                        | **Estímulo**                                                 | **Artefacto**     | **Ambiente**        |
| Candidato         | Solicita iniciar examen teórico        | Módulo de clasificación        | En alta demanda |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Iniciar examen satisfactoriamente  | Se debe poder pasar de procesar 30 usuarios por minuto a 100 usuarios por minuto hasta por 60 minutos  |         |          |

| ID                                | EC-ESC-002                                                   | Versión           | 1                   |
| :---                              | :---                                                         | :---              | :---                |
| **Fuente**                        | **Estímulo**                                                 | **Artefacto**     | **Ambiente**        |
| Administrador del sistema          | Realizar el pago a fin de mes        | El sistema         | En operación normal  |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Acreditar pagos | Se debe poder atender los pagos de 50 empresas por minuto hasta 200 empresas contratantes por minuto hasta por 60 minutos  |         |          |

## Desempeño - Latencia

| ID                                | EC-LAT-001                                                   | Versión           | 1                   |
| :---                              | :---                                                         | :---              | :---                |
| **Fuente**                        | **Estímulo**                                                 | **Artefacto**     | **Ambiente**        |
| Un candidato         | Envía la respuesta a una pregunta del examen teórico         | Módulo de clasificación        | En operación normal  |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Evalúa la correctitud de la respuesta | En menos de 0.3 segundos |         |          |

| ID                                | EC-LAT-002                                                   | Versión           | 1                   |
| :---                              | :---                                                         | :---              | :---                |
| **Fuente**                        | **Estímulo**                                                 | **Artefacto**     | **Ambiente**        |
| El sistema         | Termina de evaluar una respuesta         | Módulo de clasificación         | En operación normal  |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Recalcula la siguiente pregunta de acuerdo al nivel de adaptación requerido | En menos de 0.5 segundos |         |          |

## Seguridad - Disponibilidad

| ID                                | EC-DIS-001                                                   | Versión           | 1                   |
| :---                              | :---                                                         | :---              | :---                |
| **Fuente**                        | **Estímulo**                                                 | **Artefacto**     | **Ambiente**        |
| Un usuario         | Accede al sistema de pruebas         | El sistema         | En operación normal  |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Permite el ingreso al sistema de pruebas satisfactoriamente | El 100% de las veces |         |          |

| ID                                | EC-DIS-002                                                   | Versión           | 1                   |
| :---                              | :---                                                         | :---              | :---                |
| **Fuente**                        | **Estímulo**                                                 | **Artefacto**     | **Ambiente**        |
| Sistema de monitoreo           | Detecta indisponibilidad          | El sistema        | En estado de degradación   |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Informa al administrador del sistema u operador(es) encargado(s)  | En menos de un minuto  |         |          |

| ID                                | EC-DIS-003                                                   | Versión           | 1                   |
| :---                              | :---                                                         | :---              | :---                |
| **Fuente**                        | **Estímulo**                                                 | **Artefacto**     | **Ambiente**        |
| Sistema de monitoreo           | Detecta indisponibilidad        | El sistema        | En estado de degradación   |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Recuperación automática del sistema al estado normal   | En menos de 10 minutos   |         |          |

| ID                                | EC-DIS-004                                                   | Versión           | 1                   |
| :---                              | :---                                                         | :---              | :---                |
| **Fuente**                        | **Estímulo**                                                 | **Artefacto**     | **Ambiente**        |
| Sistema de monitoreo          | La creación automática de infraestructura, depósitos de código y permisos para una prueba técnica falla         | Módulo de selección         | Operando normalmente  |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Notificar al administrador del sistema u operador(es) encargado(s)  | El 100% de las veces  |         |          |

| ID                                | EC-DIS-005                                                   | Versión           | 1                   |
| :---                              | :---                                                         | :---              | :---                |
| **Fuente**                        | **Estímulo**                                                 | **Artefacto**     | **Ambiente**        |
| Sistema de monitoreo          | Cuando el emparejamiento de candidatos a un perfil solicitado tenga falla de tipo crash         | Motor de emparejamiento         | Operando normalmente  |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Notificar al administrador del sistema u operador(es) encargado(s)  | El 100% de las veces  |         |          |

## Seguridad - Confidencialidad

| ID                                | EC-CON-001                                                   | Versión           | 1                   |
| :---                              | :---                                                         | :---              | :---                |
| **Fuente**                        | **Estímulo**                                                 | **Artefacto**     | **Ambiente**        |
| Un usuario          | Almacena en el sistema la información de su perfil         | El sistema         | En operación normal  |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Solo personas autorizadas pueden ver la información  | El 100% de las veces  |         |          |

| ID                                | EC-CON-002                                                   | Versión           | 1                   |
| :---                              | :---                                                         | :---              | :---                |
| **Fuente**                        | **Estímulo**                                                 | **Artefacto**     | **Ambiente**        |
| Un usuario          | Realiza evaluaciones técnicas y/o psicológicas         | El sistema         | En operación normal  |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Solo los usuarios autorizados tengan acceso a los resultados de sus evaluaciones.  | El 100% de las veces  |         |          |

| ID                                | EC-CON-003                                                   | Versión           | 1                   |
| :---                              | :---                                                         | :---              | :---                |
| **Fuente**                        | **Estímulo**                                                 | **Artefacto**     | **Ambiente**        |
| Empresa          | Almacena el equipo de trabajo de un proyecto         | Módulo de equipos de trabajo         | En operación normal  |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Solo los usuarios autorizados tienen acceso a ver los datos del equipo de trabajo del proyecto.  | El 100% de las veces |         |          |

## Seguridad - Integridad

| ID                                | EC-INT-001                                                   | Versión           | 1                   |
| :---                              | :---                                                         | :---              | :---                |
| **Fuente**                        | **Estímulo**                                                 | **Artefacto**     | **Ambiente**        |
| Un usuario          | Envía su respuesta a una pregunta de la prueba técnica         | El sistema         | En operación normal  |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Mantener los datos sin modificación durante el envío | El 100% de las veces |         |          |

| ID                                | EC-INT-002                                                   | Versión           | 1                   |
| :---                              | :---                                                         | :---              | :---                |
| **Fuente**                        | **Estímulo**                                                 | **Artefacto**     | **Ambiente**        |
| Un usuario          | Envía su respuesta a una pregunta de la prueba de personalidad         | El sistema         | En operación normal  |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Mantener los datos sin modificación durante el envío  | El 100% de las veces |         |          |

| ID                                | EC-INT-003                                                   | Versión           | 1                   |
| :---                              | :---                                                         | :---              | :---                |
| **Fuente**                        | **Estímulo**                                                 | **Artefacto**     | **Ambiente**        |
| Herramienta de analítica          | Envía el resultado de una evaluación práctica completa (compuesta por la prueba técnica, examen psicológico, entrevista y ensayo)        | Sistema       | En operación normal  |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Que los datos de características de personalidad del candidato sean recibidos sin modificaciones durante el proceso de comunicación  | El 100% de las veces |         |          |

| ID                                | EC-INT-004                                                   | Versión           | 1                   |
| :---                              | :---                                                         | :---              | :---                |
| **Fuente**                        | **Estímulo**                                                 | **Artefacto**     | **Ambiente**        |
| Sistema          | Envía información del candidato al sistema contable         | Módulo de integración         | En operación normal  |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Los datos enviados se mantienen sin modificación durante el proceso de comunicación  | El 100% de las veces  |         |          |

| ID                                | EC-INT-005                                                   | Versión           | 1                   |
| :---                              | :---                                                         | :---              | :---                |
| **Fuente**                        | **Estímulo**                                                 | **Artefacto**     | **Ambiente**        |
| Empresa          | Registra la evaluación de desempeño de un recurso         | Sistema        | En operación normal  |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Se registran logs de quién, cuando, y desde que canal (web o móvil) se realizó el registro  | El 100% de las veces  |         |          |

| ID                                | EC-INT-006                                                  | Versión           | 1                   |
| :---                              | :---                                                         | :---              | :---                |
| **Fuente**                        | **Estímulo**                                                 | **Artefacto**     | **Ambiente**        |
| Usuario         | Ingresa al sistema         | Sistema         | En operación normal  |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Existen mecanismos que garanticen que solo yo puedo ingresar con mis datos de acceso  | El 100% de las veces  |         |          |

## Facilidad de modificación

| ID                                | EC-MOD-001                                                   | Versión           | 1                   |
| :---                              | :---                                                         | :---              | :---                |
| **Fuente**                        | **Estímulo**                                                 | **Artefacto**     | **Ambiente**        |
| El personal de ABC          | Desea añadir una nueva prueba técnica al sistema         | El sistema         | En operación normal  |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Se añade la nueva prueba técnica satisfactoriamente  | En menos de una hora, sin efectos secundarios.  |         |          |

| ID                                | EC-MOD-002                                                   | Versión           | 1                   |
| :---                              | :---                                                         | :---              | :---                |
| **Fuente**                        | **Estímulo**                                                 | **Artefacto**     | **Ambiente**        |
| El personal de ABC          | Desea modificar los algoritmos de clasificación de candidatos         | El sistema         | En operación normal  |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Se realiza el cambio de algoritmo satisfactoriamente  | En menos de dos horas, sin efectos secundarios.  |         |          |

## Interoperabilidad

| ID                                | EC-IOP-001                                                   | Versión           | 1                   |
| :---                              | :---                                                         | :---              | :---                |
| **Fuente**                        | **Estímulo**                                                 | **Artefacto**     | **Ambiente**        |
| Módulo de integración          | Envía información de un candidato contratado al sistema contable         | Sistema contable actual         | En operación normal  |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Recibe la información necesaria de manera completa y correcta  | El 100% de las veces  |         |          |

| ID                                | EC-IOP-002                                                   | Versión           | 1                   |
| :---                              | :---                                                         | :---              | :---                |
| **Fuente**                        | **Estímulo**                                                 | **Artefacto**     | **Ambiente**        |
| Módulo de integración          | Envía información de un candidato contratado al sistema de gestión de contratos         | Sistema de gestión de contratos actual        | En operación normal  |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Recibe la información necesaria de manera completa y correcta  | El 100% de las veces  |         |          |

## Usabilidad

| ID                                | EC-USA-001                                                   | Versión           | 1                   |
| :---                              | :---                                                         | :---              | :---                |
| **Fuente**                        | **Estímulo**                                                 | **Artefacto**     | **Ambiente**        |
| Usuario          | Selecciona un idioma de su preferencia         | Portal web         | En operación normal  |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Cambia el contenido de las etiquetas de la aplicación web al idioma seleccionado  | En el 100% de las etiquetas  |         |          |

| ID                                | EC-USA-002                                                  | Versión           | 1                   |
| :---                              | :---                                                         | :---              | :---                |
| **Fuente**                        | **Estímulo**                                                 | **Artefacto**     | **Ambiente**        |
| Usuario          | Selecciona un idioma de su preferencia         | Aplicación móvil         | En operación normal  |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Cambia el contenido de las etiquetas de la aplicación móvil al idioma seleccionado  | En el 100% de las etiquetas  |         |          |


