# HA-LAT-001 - Latencia en evaluación de correctitud de una respuesta enviada en examen teórico

## General

| **Titulo del experimento**             | Capacidad de componente "Gestor de evaluaciones" para mantener el tiempo de evaluación de correctitud de respuesta  |
| -------------------------------------- | ------------------ |
| Propósito del experimento              | Identificar la métrica y valor asociados al componente donde al incrementar la carga ya no se logre cumplir el requisito de calidad asociado a la evaluación de correctitud de respuesta                   |
| Resultados esperados                   | Métrica de procesamiento del componente "Gestor de evaluaciones" para la cual ya no se cumple el requisito de calidad |
| Recursos obtenidos                     | TODO: en proceso ...         |
| Esfuerzo total invertido               | TODO: en proceso ...         |
| Video: explicación del experimento     | [experimento 1](https://uniandes-my.sharepoint.com/:v:/g/personal/r_lugoq_uniandes_edu_co/ETtrnaz3_UdIoVVepzmKAjoBDzstLA-uZUq_Oe_Ka2xM2Q) |

## Hipótesis

| **Hipótesis de diseño**           |                                                   |
| --------------------------------- | ----------------------------------------------    |
| Punto de sensibilidad             | La capacidad del componente de Gestión de evaluaciones para cumplir con el tiempo de respuesta está sujeta a un límite de procesamiento por instancia. Este límite debe hallarse para establecer la política de escalabilidad horizontal       |
| Historia de arquitectura asociada | **HA-LAT-001 - Latencia en evaluación de correctitud de una respuesta enviada en examen teórico**<br /> **Como** candidato **cuando** envíe la respuesta a una pregunta del examen teórico **dado que** el módulo de clasificación se encuentra operando normalmente **quiero que** se evalúe la correctitud de la respuesta **para** avanzar con la siguiente pregunta. **Esto debe suceder** en menos de 0.3 segundos                      |
| Nivel de incertidumbre            | Media. Debemos confirmar que la degradación del tiempo de respuesta tenga relación directa con el límite de procesamiento por instancia, y debemos hallar dicho valor. En caso que no se cumpla, identificar otra métrica como el número de peticiones concurrentes por minuto                                                      |

## Análisis de los resultados obtenidos

### Confirmación de la hipótesis de diseño

TODO: en proceso ...

### Impacto en la arquitectura

- En caso de que la hipótesis se haya confirmado, explique las decisiones de arquitectura que favorecieron el resultado
- En caso de que los resultados del experimento no hayan sido favorables, explique por qué y cuáles cambios realizaría en el diseño

TODO: en proceso ...

### Flujo implementado

Link al repositorio: https://github.com/muniter/Alpaca-ABCJobs/tree/master/experimento1/abcjobs

* Configuración de AWS RDS (100%)

![rds-1](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/c3c40804-ec0f-4c4e-ac27-4bdab2d62f55)

![rds-2](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/753eacc3-cc3f-4448-923a-ea7eb378552b)

* Desarrollo de componente Gestor de evaluaciones (80%)

![app-1](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/12b93829-8f47-4309-8225-6064aa602f92)

* Desarrollo y despliegue de base de datos (70%)

![rds-3](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/60279820-2d69-4667-8315-9aa158c2e672)

* Configuración de contenedor (100%)

![app-2](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/d8e857d6-d11b-4fad-ad27-b8f9bcfdf49e)

* Configuración de AWS ECS y Fargate
* Configuración de AWS Elastic Cache
* Desarrollo de cliente locust
* Definición de escenarios (entradas, salidas, métricas, ...)
* Ejecución del experimento y análisis de resultados

## Evidencias

![api-1](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/bab76772-4bc4-46e6-aa7f-a0e331099650)

![api-2](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/2ebc387b-333a-4bd1-a309-0e6cc44a60fc)

