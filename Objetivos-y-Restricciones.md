# Objetivos y restricciones

## Objetivos de Negocio

| Objetivo de Negocio 1                           |                                                                                                     |
| :---                                            | :---                                                                                                |
| Descripción del objetivo                        | Aumentar la presencia de ABC a nivel internacional.                                                 |
| Tiempo de cumplimiento                          | 5 años                                                                                              |
| Mejora esperada al negocio                      | Se espera tener presencia en más de los 8 países en los que actualmente se encuentra ABC.           |
| Cómo puede afectar la arquitectura del sistema  | Al momento de crear la arquitectura, se debe pensar en la posibilidad de escalamiento de los servicios en diferentes ubicaciones geográficas en busca de reducir la latencia, y tal vez prevenir el incumplimiento de regulaciones                   |

| Objetivo de Negocio 2                           |                                                                                                     |
| :---                                            | :---                                                                                                |
| Descripción del objetivo                        | Posicionamiento estratégico de ABC en Latinoamérica                                                 |
| Tiempo de cumplimiento                          | 5 años                                                                                              |
| Mejora esperada al negocio                      | Se espera que ABC se convierta en uno de los 5 proveedores de recursos profesionales de TI más importantes de Latinoamérica.                                                                                                                           |
| Cómo puede afectar la arquitectura del sistema  | Al diseñar la arquitectura se debe considerar la capacidad de escalamiento tanto horizontal como vertical para soportar altas cargas.                                                                                                                    |

| Objetivo de Negocio 3                           |                                                                                                     |
| :---                                            | :---                                                                                                |
| Descripción del objetivo                        | Aumento en la cantidad de recursos técnicos y clientes                                              |
| Tiempo de cumplimiento                          | 2 años                                                                                              |
| Mejora esperada al negocio                      | Se espera que ABC cuente con más de 30.000 recursos técnicos en TI registrados y forme asociaciones con más de 500 empresas en total                                                                                                                        |
| Cómo puede afectar la arquitectura del sistema  | Al diseñar la arquitectura se debe considerar la capacidad de escalamiento tanto horizontal como vertical para soportar altas cargas. </br>También se deben contemplar posibles cantidades masivas y alto flujo de datos en la capa de almacenamiento.   |

## Restricciones de Negocio

| Restricción de Negocio 1                        |                                                                                                     |
| :---                                            | :---                                                                                                |
| Descripción                                     | Una primera versión de la aplicación debe estar finalizada en 16 semanas                            |
| Usuario que expresa la restricción              | Directivos ABC                                                                                      |
| Justificación                                   | Se solicita una primera versión incluyendo un conjunto mínimo de requerimientos especificados por el cliente para evaluar los avances del grupo de trabajo en las primeras 16 semanas de ejecución del proyecto                                              |
| Cómo puede afectar la arquitectura del sistema  | Se debe preferir el uso de tecnologías conocidas por el equipo encargado, ya que hay poco tiempo de experimentación                                                                                                                                         |

| Restricción de Negocio 2                        |                                                                                                     |
| :---                                            | :---                                                                                                |
| Descripción                                     | La arquitectura y diseño base de la solución deberá estar terminados en 8 semanas                   |
| Usuario que expresa la restricción              | Directivos ABC                                                                                      |
| Justificación                                   | Para lograr el alcance de la restricción de negocio #1, se solicita que la arquitectura y diseño sobre los cuales se construirá la versión base de la aplicación estén terminados en 8 semanas.                                                          |
| Cómo puede afectar la arquitectura del sistema  | Lo ideal sería que el diseño permitiera desarrollar y desplegar el producto de forma gradual y modular. </br>Se debe priorizar el diseño detallado de las funcionalidades requeridas en la versión base                                                |

## Restricciones de Tecnología

| Restricción de Tecnología 1                     |                                                                                                     |
| :---                                            | :---                                                                                                |
| Descripción                                     | El despliegue de back-end y front-end debe ser en nube                                              |
| Usuario que expresa la restricción              | Directivos ABC                                                                                      |
| Justificación                                   | Aunque no se especifica la justificación, el usuario solicita que tanto el back-end como el front-end sean desplegados en la nube, posiblemente en busca de garantizar una mayor disponibilidad y una mejor escalabilidad de ABC Jobs teniendo en cuenta los objetivos de crecimiento planteados.                                                                                                                    |
| Cómo puede afectar la arquitectura del sistema  | Al seleccionar las tecnologías y componentes se debe considerar que sea posible y sencillo su despliegue en el proveedor de nube seleccionado.                                                                                                        |

| Restricción de Tecnología 2                     |                                                                                                     |
| :---                                            | :---                                                                                                |
| Descripción                                     | La app móvil no debe ser una app web responsive                                                     |
| Usuario que expresa la restricción              | Directivos ABC                                                                                      |
| Justificación                                   | No se especifica explícitamente, pero puede que para la aplicación de ABC Jobs se deseen algunas funcionalidades offline, mejor acceso al hardware del dispositivo y presencia en la tienda correspondiente al sistema operativo móvil                   |
| Cómo puede afectar la arquitectura del sistema  | Al escoger la tecnología de la aplicación móvil se debe seleccionar una que permita realizar aplicaciones nativas o híbridas                                                                                                                         |