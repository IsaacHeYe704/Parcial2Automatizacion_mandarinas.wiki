# Parcial 2 Automatización y control de procesos.

## Equipo de trabajo

* Juan Nicolás Canchón Medina
* Isaac Herrera Yepes
* Laura Valentina Mayorga Forero
* Sebastián Rivera Martinez

## Introducción 

La automatización de procesos se ha convertido en una herramienta clave para aumentar la eficiencia y la productividad en todo tipo de organizaciones. Esta tecnología consiste en la aplicación de software y hardware para realizar tareas repetitivas y monótonas de forma autónoma, lo que permite que los empleados se centren en tareas de mayor valor agregado y creatividad. La automatización de procesos puede utilizarse en diversas áreas, desde la fabricación hasta la atención al cliente, pasando por la gestión de recursos humanos y finanzas. Gracias a sus beneficios, cada vez son más las empresas que están implementando esta tecnología en sus procesos, con el objetivo de mejorar su competitividad y adaptarse a un entorno cada vez más digitalizado.

Teniendo esto en cuenta se ha desarrollado la implementación de la automatización del proceso de empaque de mandarinas de exportación para la empresa Fruver1A S.A.

## Proceso a automatizar

Unos operarios reciben contenedores  con las  cosechas.  Seguido,  los  operarios colocan las mandarinas con  calidad  de  exportación  (sin manchas,  grandes) sobre  una primera banda  transportadora. Otros  operarios recogen las mandarinas de  la primera banda y las empacan dentro de cajas, de a 50 mandarinas cada una. Las cajas (vacías) están dispuestas sobre una  segunda banda  transportadora activada  de  forma  manual por  un  operario a  medida  que  se  van llenando las cajas para su posterior alistamiento y despacho. Las mandarinas que no son de exportación, pasan por un proceso similar para el consumo local. Con la automatización, se busca aumentar la producción con calidad de exportación a 100 cajas diarias.


## Requerimientos del proyecto

A partir del proceso anteriormente descrito y la problemática planteada por Fruver1A S.A. Se realiza el levantamiento de requerimientos, donde se expresan los principales puntos a tener en cuenta a la hora de proponer una solución y diseñar el prototipo.

* **Requerimiento funcional 1**

|Identificación del requerimiento funcional|RF-1|
|------------------------------------------|----|
|Nombre|Automatización del proceso.|
|Características|El sistema debe contar con sensores y actuadores.|
|Descripción|El proceso debe estar debe contar con la mínima intervención humana, y se debe automatizar utilizando PLC, sensores y actuadores.|
|Prioridad|Alta.|

* **Requerimiento funcional 2**

|Identificación del requerimiento funcional|RF-2|
|------------------------------------------|----|
|Nombre|Bandas transportadoras.|
|Características|El sistema debe contar con dos bandas transportadoras.|
|Descripción|Se requieren dos banda transportadora para trasladar las mandarinas desde la zona de recepción hasta la zona de empaque y una que mueva la caja de la zona de empaque para traer una caja vacía.|
|Prioridad|Alta.|

* **Requerimiento funcional 3**

|Identificación del requerimiento funcional|RF-3|
|------------------------------------------|----|
|Nombre|Sistema de conteo.|
|Características|El sistema debe contar las mandarinas en la caja actual.|
|Descripción| Se necesita un sistema de empaque automático que permita empacar un numero exacto de mandarinas por caja (50).|
|Prioridad|Alta.|

* **Requerimiento funcional 4**

|Identificación del requerimiento funcional|RF-4|
|------------------------------------------|----|
|Nombre|Meta de producción.|
|Características|El sistema debe aumentar la producción de cajas empaquetadas.|
|Descripción| Se necesita un sistema que cumpla con una meta de cajas de mandarinas al día (100). |
|Prioridad|Alta.|

* **Requerimiento funcional 5**

|Identificación del requerimiento funcional|RF-5|
|------------------------------------------|----|
|Nombre|Sistema de activación de banda transportadora.|
|Descripción|Se necesita un sistema para activar la banda transportadora de las mandarinas para transportarlas a la zona de empaque y que se detenga cuando la otra banda se active.|
|Prioridad|Alta.|

* **Requerimiento funcional 6**

|Identificación del requerimiento funcional|RF-6|
|------------------------------------------|----|
|Nombre|Funcionamiento seguro e inmediato|
|Descripción|El botón de pausa debe estar diseñado para detener el proceso de manera inmediata y segura ante cualquier contingencia o problema que se presente durante la producción.|
|Prioridad|Alta.|

## Acta de reunión y evaluación

Para la realización de la propuesta que da solución a la problemática, el equipo de trabajo realizó diferentes reuniones donde se evaluaron los requerimientos del proyecto, se asignaron roles y tareas a cada integrante y posteriormente se evaluó la realización de las mismas y los pasos a seguir según la retroalimentación dada, como soporte de esto se crearon dos actas que se pueden consultar en los siguiente enlaces.

* [Acta de reunión.](https://github.com/IsaacHeYe704/Parcial2Automatizacion_mandarinas/blob/161c16feb0fb8e0144252cf61bd721b63e405ae5/Actas%20de%20reuniones/Acta%20de%20Reuni%C3%B3n.pdf)

* [Acta de evaluación.](https://github.com/IsaacHeYe704/Parcial2Automatizacion_mandarinas/blob/161c16feb0fb8e0144252cf61bd721b63e405ae5/Actas%20de%20reuniones/Acta%20de%20evaluaci%C3%B3n.pdf)

## Etapas del diseño

Los siguientes pasos se llevaron a cabo para implementar el diseño de la solución:

### **1.	Identificación de entradas, salidas y variables internas**

A continuación se muestran las diferentes entradas, salidas y variables usadas en la construcción del sistema y sus respectivas características y el uso que se les da.

![](https://github.com/IsaacHeYe704/Parcial2Automatizacion_mandarinas/blob/4e4aa3a7967416839cf74f4bc5ce2e802b1f39ec/diagramas/diagrama%20de%20variables.png)

### **2.	Diseño del diagrama de estados**

A continuación se muestra el diagrama de estados propuesto para identificar los estados de las entradas y salidas del sistema en diferentes etapas del proceso.

![](https://github.com/IsaacHeYe704/Parcial2Automatizacion_mandarinas/blob/4e4aa3a7967416839cf74f4bc5ce2e802b1f39ec/diagramas/diagramaDeEstados.png)

 
### **3. Diseño del sistema en CODESYS:**

Se ha desarrollado un sistema automatizado y simulado utilizando la plataforma CoDeSys y el lenguaje Ladder para satisfacer los requisitos identificados de la problemática planteada por Fruver 1A S.A. Este sistema incluye diferentes flujos anteriormente descritos, cada uno con estados, variables y eventos que garantizan el correcto funcionamiento del sistema. Además, se ha implementado una HMI (Interfaz humano-máquina) que permite la interacción con el usuario y la visualización de los estados y variables del sistema a través de indicadores y animaciones. La HMI también permite el inicio, paro y reinicio del sistema.

[Proyecto CoDeSys](https://github.com/IsaacHeYe704/Parcial2Automatizacion_mandarinas/tree/main/codigos/codesysCodeProject)

[Documentación CoDeSys](https://github.com/IsaacHeYe704/Parcial2Automatizacion_mandarinas/blob/b690ff967209b5dd5fd957d5c220edb168005fb6/Documentaci%C3%B3n/documentacionCodeSys.pdf)

La información presentada por la HMI tiene como objetivo lograr que a través de un entorno gráfico indican el estado de diversos procesos, variables y puntos en el tiempo mediante indicadores luminosos, botones y visualización de variables. Además, se puede observar el sistema diseñado mediante animaciones, iconos y colores. Dicha interface y su funcionamiento se puede visualizar en el siguiente video.

[![Watch the video](https://github.com/IsaacHeYe704/Parcial2Automatizacion_mandarinas/blob/fdf5f933184604d0d2c71bbf330738f46dc190ea/imagenes/Hmi.png)](https://www.youtube.com/watch?v=1ccf6BKntxw&ab_channel=IsaacHerrera)
  
### **4. Diseño del sistema PLC**

_4.1 Diseño del diagrama de las conexiones eléctricas_

Para la realización del código en OpenPLC se realiza en primer lugar un diagrama de las conexiones como guía a la hora de conectar el PLC a los diferentes componentes electrónicos, a continuación se muestra el diagrama usado.

![Diagrama conexiones eléctricas](https://github.com/IsaacHeYe704/Parcial2Automatizacion_mandarinas/blob/8acf2cb560ff22f50c855f17101aae2cadd426e6/Diagramas_imagenes/Diagramadecircuito.jpeg)

_4.2 Documentación y código OpenPLC_

De igual manera se programo el sistema en la plataforma OpenPLC siguiendo el mismo lenguaje, donde a partir del diagrama mostrado anteriormente se definieron entradas y salidas correspondientes a actuadores como sensores, botones, motores e indicadores lumínicos. Esto ha permitido el posterior uso de el microcontrolador Arduino UNO como PLC usando la lógica programada y el cual estará conectado a los diferentes componentes electrónicos físicos. En los links que se encuentran a continuación se puede consultar el código y la documentación de lo realizado en OpenPLC.

[Proyecto OpenPLC.](https://github.com/IsaacHeYe704/Parcial2Automatizacion_mandarinas/tree/main/codigos/openPLCCodeProject)

[Documentación OpenPLC.](https://github.com/IsaacHeYe704/Parcial2Automatizacion_mandarinas/blob/44bc7e7cca3cad27aaca8e51943104afab54984d/Documentaci%C3%B3n_codigo/documentacionOpenPLC.pdf)

### **5.	Prototipo físico**

El prototipo se construyo mediante la utilización de materiales como Arduino UNO que cumple el rol de un PLC, motorreductores los cuales mueven las bandas transportadoras, leds usados como indicadores lumínicos, cableado y conectores, un sensor de distancia infrarrojo HW201 el cual gracias a la calibración de distancias mediante su potenciómetro envía una señal al PLC cuando detecta un objeto, entre otros materiales de papelería para la estructura. El prototipo se construyo para ejemplificar la automatización de las diferentes líneas y bandas del proceso de empaquetado de mandarinas. Además, cuenta con un panel de control o controlador con botones para el control de start, pausa y restart del sistema ademas de los indicadores lumínicos. 


_5.1. Diseño del prototipo_

Para la realización del prototipo en primer lugar se realizo un boceto del diseño que pensaba implementar, para así tener una base de lo que se piensa construir, a continuación se muestra una imagen del modelo planteado.

![](https://github.com/IsaacHeYe704/Parcial2Automatizacion_mandarinas/blob/5258edc953820a30b719c742234fdef8f2a61413/diagramas/WhatsApp%20Image%202023-04-08%20at%206.54.31%20PM.jpeg)

_5.2 Video del funcionamiento_

Después de la realización del proceso se procede a realizar la construcción del prototipo físico, la conexión del circuito y la unión de estos, a continuación se puede observar un video del funcionamiento de este.

[![Watch the video](https://github.com/IsaacHeYe704/Parcial2Automatizacion_mandarinas/blob/fdf5f933184604d0d2c71bbf330738f46dc190ea/imagenes/ModeloFisico.jpeg)](https://www.youtube.com/watch?v=DuqHSRfgPUI)

