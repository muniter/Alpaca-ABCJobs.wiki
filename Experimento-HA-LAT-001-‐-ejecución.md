# HA-LAT-001 - Latencia en evaluación de correctitud de una respuesta enviada en examen teórico

## General

| **Titulo del experimento**             | Capacidad de componente "Gestor de evaluaciones" para mantener el tiempo de evaluación de correctitud de respuesta  |
| -------------------------------------- | ------------------ |
| Propósito del experimento              | Identificar la métrica y valor asociados al componente donde al incrementar la carga ya no se logre cumplir el requisito de calidad asociado a la evaluación de correctitud de respuesta                   |
| Resultados esperados                   | Métrica de procesamiento del componente "Gestor de evaluaciones" para la cual ya no se cumple el requisito de calidad |
| Resultados obtenidos                   | La hipótesis de diseño no se cumplió ya que se esperaba que el porcentaje de cpu tuviera una correlación directa con la alta demanda por peticiones concurrentes incrementales, sin embargo, los experimentos mostraron que el valor de cpu es un valor estadístico de los últimos x minutos, por lo tanto no es una buena medida para escenarios donde pueda cambiar la demanda abruptamente, en cambio si lo es en escenarios donde la demanda se incremente paulatinamente, lo cual permite calcular una estadística más oportuna e incrementar la capacidad en esa misma medida. <br><br> Al refutar la hipótesis de diseño, el experimento mostró resultados consistentes asociados al número de peticiones que recibe, es decir, al ejecutar varias veces el experimento con los mismos parámetros, se mantenian resultados similares. Lo anterior permitió identificar que la métrica más cercana para indicar cuando incrementar la carga, es la cantidad de request concurrentes. <br><br> **Métrica de incremento de carga: cantidad de requests concurrentes** - se evidencia que una máquina micro de AWS con bajas características es capaz de atender hasta aproximadamente 60 peticiones concurrentes cumpliendo el ASR de 300 ms y sin generar indisponibilidad ni reemplazo de la instancia, por lo tanto un valor estimado para realizar escalamiento horizontal son 50 requests concurrentes. <br><br> Por otra parte, se evidencia un muy buen desempeño del sistema al mantener una copia de procesamiento activa (es decir, 2 contenedores) desde el inicio, ya que la distribución de carga impacta significativamente en la latencia de evaluación de respuesta y en el uso de la capacidad de los contenedores; además permite usar la métrica de incremento de carga de 50 requests (límite para 1 contenedor) de tal forma que el sistema de auto escalamiento logre capturar el evento y oportunamente haya creado la instancia cuando la demanda ya se acerque a los 150 request que es capaz de responder con dos contenedores |
| Esfuerzo total invertido               | 30 horas hombre        |

## Hipótesis

| **Hipótesis de diseño**           |                                                   |
| --------------------------------- | ----------------------------------------------    |
| Punto de sensibilidad             | La capacidad del componente de Gestión de evaluaciones para cumplir con el tiempo de respuesta está sujeta a un límite de procesamiento por instancia. Este límite debe hallarse para establecer la política de escalabilidad horizontal       |
| Historia de arquitectura asociada | **HA-LAT-001 - Latencia en evaluación de correctitud de una respuesta enviada en examen teórico**<br /> **Como** candidato **cuando** envíe la respuesta a una pregunta del examen teórico **dado que** el módulo de clasificación se encuentra operando normalmente **quiero que** se evalúe la correctitud de la respuesta **para** avanzar con la siguiente pregunta. **Esto debe suceder** en menos de 0.3 segundos                      |
| Nivel de incertidumbre            | Media. Debemos confirmar que la degradación del tiempo de respuesta tenga relación directa con el límite de procesamiento por instancia, y debemos hallar dicho valor. En caso que no se cumpla, identificar otra métrica como el número de peticiones concurrentes por minuto  |

## Video de explicación del experimento

> Flujo del experimento: [experimento 1](https://uniandes-my.sharepoint.com/:v:/g/personal/r_lugoq_uniandes_edu_co/ETtrnaz3_UdIoVVepzmKAjoBDzstLA-uZUq_Oe_Ka2xM2Q) 

## Análisis de los resultados obtenidos

### Confirmación de la hipótesis de diseño

La hipótesis de diseño se refuta a causa de no encontrar correlación oportuna del procesamiento con la demanda, sin embargo, se logra identificar una correlación entre capacidad de máquina con cantidad de peticiones que un contenedor puede llegar a atender, de esta forma, aunque se refuta la hipótesis, si se logra el propósito del experimento y se identifica la configuración estimada de escalamiento horizontal:

> métrica: 50 peticiones concurrentes  
> número mínimo de contenedores: 2  
> auto-scaling: mínimo: 2, máximo: 3  

### Impacto en la arquitectura

El resultado del experimento no refleja cambios en la arquitectura por las siguientes razones:

- Se reafirma que el escalamiento horizontal es una decisión de diseño que aporta a la latencia del ASR, ya que permite extender la capacidad y distribuir la carga, lo cual al final se refleja en mejores tiempos de evaluación de correctitud de respuestas
- Se reafirma el uso del balanceador de carga como mecanismo que permite distribuir la demanda satisfactoriamente y de manera transparente al cliente, encapsulando la capacidad de administrar la elasticidad del sistema dinámicamente sin afectar a quién consume el servicio
- Se reafirma el uso de la base de datos RDS de AWS la cual tuvo un desempeño muy bueno en los escenarios con pocos y muchos datos

### Flujo implementado

- Endpoint del balanceador: http://lb-abcjobs-exp-1-v2-1155292492.us-east-1.elb.amazonaws.com/checkanswer/1/4

- Experimento - directorio principal: https://github.com/muniter/Alpaca-ABCJobs/tree/master/experimento1
  - Servicio: https://github.com/muniter/Alpaca-ABCJobs/tree/master/experimento1/abcjobs
  - Análisis - notebook Jupyter: en el notebook se encuentra documentado el código que consume el servicio de manera incremental y concurrente, y genera las gráficas a partir de la respuesta del servicio
    - https://github.com/muniter/Alpaca-ABCJobs/tree/master/experimento1/analisis 

#### Configuración de AWS RDS 

![rds-1](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/c3c40804-ec0f-4c4e-ac27-4bdab2d62f55)

![rds-2](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/753eacc3-cc3f-4448-923a-ea7eb378552b)

#### Desarrollo de componente Gestor de evaluaciones 

![servicio](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/953aed93-4e00-4fb9-bdab-0d774f9826d8)

#### Desarrollo y despliegue de base de datos 

![rds-3](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/60279820-2d69-4667-8315-9aa158c2e672)

#### Configuración de contenedor 

![docker](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/b93d2659-b743-4514-8e38-b480a83f49b3)

#### Configuración de AWS ECR

![ecr](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/e3316109-3d79-4e47-8216-7d524e3e639d)

#### Configuración del balanceador de carga

![LB-1](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/920eaa0a-7de7-45a1-b522-af70607e1938)

![LB-2](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/3282b78b-e32d-43ea-a6c3-fd1811ebe1d1)

#### Configuración de target

![target-1](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/e535b748-8906-495a-bbfb-e439e1829871)

#### Configuración de tarea - Fargate

![task-fargate](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/67d8c1b5-e714-4229-98da-ea6349bd58b5)

#### Configuración de servicio

![Service-1](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/15c81fad-a456-48e6-bd9c-347c560835fb)

#### Confirmación de ejecución

![ejecución](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/be54cf57-44f1-459f-811c-7e4cb811b2d8)

#### Desarrollo de cliente - notebook Jupyter (el cuaderno se encuentra documentado para más detalles)

![notebook](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/f4c4520d-1113-4dc9-8ad9-2e2d1db8944c)

#### Flujo de análisis

**/checkanswer/{question_id}/{answer_id}**: este servicio evalua la correctitud de la respuesta `{answer_id}` a la pregunta `{question_id}`. Su response es de la forma:  

`response: <Response [200]>, data: {'ok': True, 'status': 'Wrong', 'message': 'Wrong answer', 'latency_ms': 4, 'cpu_perc': 0.61, 'mem_perc': 23.2}`  
`response: <Response [200]>, data: {'ok': True, 'status': 'Right', 'message': 'Right answer', 'latency_ms': 3, 'cpu_perc': 0.61, 'mem_perc': 23.2}`  

donde se obtiene si la respuesta es correcta o incorrecta `status`, el tiempo `latency_ms` que tardó en validar la correctitud de la respuesta, el porcentaje `cpu_perc` de uso de la cpu y el porcentaje `mem_perc` de memoria de la máquina (*contenedor) donde se ejecuta el servicio 

**call_service(iteration)**: llamado concurrente del servicio de validación de respuesta `/checkanswer`  
- a partir de la iteración `iteration` calcula el número de llamadas concurrentes `num_async_calls` a ejecutar  
- genera una lista dinámica de urls con preguntas y respuestas aleatorias  
- a través de `grequests.get(link)` se realiza el llamado concurrente de las urls generadas  
- a través de `grequests.map(our_requests)` se obtiene los responses de cada petición  

*El algoritmo de incremento de peticiones concurrentes genera el siguiente resultado:*  
- peticiones concurrentes: incrementa el número de peticiones concurrentes sumando el número de iteración actual
- peticiones acumuladas: es la suma de todas las peticiones concurrentes realizadas

| iteración | # peticiones concurrentes | # peticiones acumuladas      |
|       --: |                       --: |                          --: |
|         1 |                         1 |                            1 | 
|         2 |                         3 |                            4 | 
|         3 |                         6 |                           10 | 
|         4 |                        10 |                           20 | 
|         5 |                        15 |                           35 | 
|         n |            sum(iteracion) | sum(peticiones concurrentes) | 

#### Gráfica

##### Flujo de operación:  

`fig, (ax0, ax1, ax2, ax3) = plt.subplots(4, 1, constrained_layout = True, figsize=(10,7))`:   
**subplots**: genera 4 filas y 1 columna  
**fig**: retorna el objeto figura para graficar  
**ax0, ax1, ax2, ax3**: son las 4 gráficas para concurrencia, latencia, cpu y memoria respectivamente  

`animation.FuncAnimation(fig, update_plot, data_gen, interval=500, repeat=False, cache_frame_data=False)`:  
**animation.FuncAnimation**: realiza la animación que permite ver como se grafican los resultados a medida que se realizan las peticiones  
**data_gen**: es la función que genera periódicamente los datos a graficar
**update_plot**: es la función que refresca la gráfica para cada iteración  
**interval**: es el intervalo de tiempo en milisegundos entre cada iteración  

`data_gen()`: para cada iteración realiza el llamado del servicio de evaluación de respuesta indicando la iteración correspondiente, obtiene todos los responses y asigna los valores recibidos de latencia, cpu y memoria a los arrays de datos

`update_plot(n)`: a partir del número actual de peticiones concurrentes `n` actualiza cada línea `line[x]` gráfica para los `n` valores actuales

* Ejemplo de gráfica

![grafica](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/48b6c5dc-2b4c-4072-9d08-c05dbda0607c)

#### Escenarios, ejecución y análisis de resultados

##### Escenarios con 1 contenedor

| Escenario           | Entradas            | Análisis               | Imagen  |
| ------------------- | ------------------- | ---------------------- | ------- |
| 5 iteraciones       | 1 contenedor <br> menos de 10 preguntas en bd  | Se generan hasta 15 peticiones concurrentes, sin embargo la latencia de evaluación de respuesta se mantiene por debajo de los 300 ms. Se observan picos de cpu, sin embargo son momentaneos y no afectan los promedios. La memoria se mantiene estable. Se cumple el ASR de 300 ms  |  ![1_contenedor_5_iteraciones](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/aec2ed32-a441-4dd8-8932-b345327c5b92)  |
| 10 iteraciones      | 1 contenedor <br> menos de 10 preguntas en bd  | Se generan hasta 55 peticiones concurrentes, sin embargo se mantiene el comportamiento de latencia, cpu y memoria. Se cumple el ASR de 300 ms  | ![1_contenedor_10_iteraciones](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/7670422d-9124-4231-ae64-9684a2879950) |
| 15 iteraciones      | 1 contenedor <br> menos de 10 preguntas en bd  | Se generan hasta 120 peticiones concurrentes, sin embargo en alrededor de 65 peticiones concurrentes la latencia sobrepasa los 300 ms. A pesar que la cpu tiene picos altos, no se observa saturación permanente. La memoria permanece estable. **No se cumple el ASR de 300 ms**  | ![1_contenedor_15_iteraciones](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/7c4e3d27-9129-48d7-842c-9ee8b069642b) |
| 5 iteraciones       | 1 contenedor <br> 10.000 preguntas en bd  | Mantiene un comportamiento similar al escenario con pocas preguntas, aumenta un poco la latencia pero no significativamente. Se cumple el ASR de 300 ms  | ![1_contenedor_5_iteraciones_10k_bd](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/c81712b3-5c13-4ea2-bf4b-a01d044590d1) <br> ![1_contenedor_5_iteraciones_10k_bd-2](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/70b1d1a3-5dd7-43ad-9500-06a9eb418e7f) |
| 10 iteraciones      | 1 contenedor <br> 10.000 preguntas en bd  | Mantiene un comportamiento similar al escenario con pocas preguntas, aumenta un poco la latencia pero no significativamente. Se cumple el ASR de 300 ms  | ![1_contenedor_10_iteraciones_10k_bd](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/c1afbc7e-22f3-481a-926c-f5255a8d2f2f) |
| 10 iteraciones      | 1 contenedor <br> 10.000 preguntas en bd  | Mantiene un comportamiento similar al escenario con pocas preguntas, aumenta la latencia alrededor de los mismas 65 peticiones concurrentes. **No se cumple el ASR de 300 ms**  | ![1_contenedor_10_iteraciones_10k_bd](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/c1afbc7e-22f3-481a-926c-f5255a8d2f2f) |

| Plataforma          | Imagen            | Análisis               | 
| ------------------- | ----------------- | ---------------------- | 
| Load Balancer       | ![1_contenedor_lb](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/3a75f828-973c-4a3c-aed2-2e704c546acf) | no se observa saturación, sin embargo se observan errores 500 relacionados al momento donde el servicio supera los 300 ms |
| Servicio            | ![1_contenedor_service](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/490ea351-ed93-4198-9707-e916c63fadc6) | el servicio consume hasta un 56% de cpu y un 7% de memoria, por lo cual no se observa saturación de procesamiento |
| Tareas              | ![1_contenedor_eventos](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/62d8ac34-e32a-4ca0-842a-56d92b3457fb) | se identifica que al momento de en que se alcanzan las 65 peticiones el servicio de salud /ping empieza a fallar o tener timeout, por lo cual hay redespliegue del contenedor, por ese motivo hay un punto intermedio con altos tiempos de latencia mientras el contenedor se reestablece, y tiempos bajos nuevamente cuando el contenedor ya se encuentra funcional |
| Database            | ![1_contenedor_database](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/ae7b34ca-1ffe-4426-a718-08fceebd9d5f) <br> ![1_contenedor_database-2](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/b1887be0-04bd-4a34-8a75-0ffedca1b2c3) <br> ![1_contenedor_database-3](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/973b9fd3-f528-4272-a375-0927825c9d00) | No se observa un impacto significativo en las capacidades de la base de datos, los queries más costosos están asociados al commit al insertar los 10.000 datos, más no en consulta |

##### Escenarios con 2 contenedores

| Despliegue           | Servicio actualizado  | Resultado |
| -------------------- | --------------------- | --------- |
| ![2_contenedores_despliegue-1](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/4f1a5f06-536c-4dec-9e5b-2fb5333cac78) | ![2_contenedores_despliegue-2](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/bb41bb34-8fe4-4cdd-8a59-f172343da97c) | Despliegue del segundo contenedor satisfactorio | 

| Escenario           | Entradas            | Análisis               | Imagen  |
| ------------------- | ------------------- | ---------------------- | ------- |
| 5 iteraciones       | 2 contenedores <br> menos de 10 preguntas en bd  | Se observan latencias por debajo de los 100 ms, se observan menos picos de cpu comparado con 1 contenedor. En términos generales se observa un mejor desempeño. Se cumple el ASR de 300 ms  | ![2_contenedor_5_iteraciones](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/2bb0ad17-dead-424f-9bc2-976539dd2948) |
| 10 iteraciones      | 2 contenedores <br> menos de 10 preguntas en bd  | Se continua observando un mejor desempeño en latencia y en reducción de picos de cpu. Se cumple el ASR de 300 ms | ![2_contenedor_10_iteraciones](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/d0f20cec-28ba-410d-a83a-19af09d6764c) |
| 15 iteraciones      | 2 contenedores <br> menos de 10 preguntas en bd  |  En este punto se observa un desempeño mucho mejor que con un contenedor, se logran alcanzar hasta 120 peticiones concurrentes sin generar latencia mayor a 300 ms y sin lanzar un reemplazo de instancias. Se cumple el ASR de 300 ms | ![2_contenedor_15_iteraciones](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/851e6259-d352-411e-ac6e-70faab554129) |
| 20 iteraciones      | 2 contenedores <br> menos de 10 preguntas en bd  | Se generan hasta 155 peticiones concurrentes antes de generar indisponibilidad y reemplazo de instancias. El comportamiento se mantiene, altos picos de latencia durante el reemplazo de instancias y tiempos bajos nuevamente al reestablecerse. **No se cumple el ASR de 300 ms** | ![2_contenedor_20_iteraciones](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/26e576f9-7b16-4a06-b047-cab904a62aa8) |

Plataforma: mantiene un comportamiento similar, no se identifica afectación significativa

##### Escenarios con 2 contenedores y autoscaling

![autosc_contenedor_config](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/f371262a-ed0d-407d-8f0e-90bc03c98c5f)

| Escenario           | Entradas            | Análisis               | Imagen  |
| ------------------- | ------------------- | ---------------------- | ------- |
| 5 iteraciones       | 2 contenedores + autoscaling a 3 <br> menos de 10 preguntas en bd  | Se observa alto desempeño de latencia cercana a 0. Se cumple el ASR de 300 ms | ![autosc_contenedor_5_iteraciones](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/394060b6-b790-4b62-b145-47a8cfe179ab) |
| 10 iteraciones      | 2 contenedores + autoscaling a 3 <br> menos de 10 preguntas en bd  | Mantiene resultados de latencia bajo el umbral con pocos picos. Se cumple el ASR de 300 ms | ![autosc_contenedor_10_iteraciones](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/15024baf-09f2-47de-bc0d-36c09688b252) |
| 15 iteraciones      | 2 contenedores + autoscaling a 3 <br> menos de 10 preguntas en bd  | Mantiene resultados de latencia bajo el umbral con tendencia al alza al final. Se cumple el ASR de 300 ms | ![autosc_contenedor_15_iteraciones](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/cdb0869b-2895-46c3-b260-27e20e22b5bf) |
| 20 iteraciones      | 2 contenedores + autoscaling a 3 <br> menos de 10 preguntas en bd  | Mantiene resultados de latencia cercanos al umbral con algunos picos que lo sobrepasan, sin embargo, en términos generales se cumple el ASR de 300 ms a través del uso de múltiples copias de procesamiento y auto escalamiento horizontal. Para este punto, se alcanzan a ejecutar hasta 200 peticiones concurrentes | ![autosc_contenedor_20_iteraciones](https://github.com/muniter/Alpaca-ABCJobs/assets/98927955/3b27cd1c-d057-4eff-ab46-ca69e3027379) |

Plataforma: mantiene un comportamiento similar, no se identifica afectación significativa
