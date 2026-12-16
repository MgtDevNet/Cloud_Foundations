# Costo total de propiedad
En la infraestructura tradicional existen varios costos fijos, tambíen conocidos cómo inversión de capital que incluye gastos de instalaciones, hardware, licencias y personal de mantenimiento y en su lugar nuevamente la infraestructura en la nube el cliente paga por lo que usa y el esacalado ascendente o descendente es muy sencillo (contrario a la infraestructura tradicional). Calcular los costos es fácil, ya que dependen solamente de lo usos de los servidores.  

Comparar un servidor físico propio es difícil compararlo con la nube de AWS pues son opciones diferentes, además, usan distintos conceptos y terminos, entonces **¿Cómo identificar la mejor opción?** puede identificarse la mejor opción comparando una solución física con la solución en la nube, pero para hacer esta comparación adecuada hay que entender el siguiente término financiero: 

## COSTO TOTAL DE PROPIEDAD (TCO)
El costo total de propiedad es la estimación financiera que ayuda a identificar los costos directos e indirectos de un sistema. 

¿Por qué usarlo?

* Para comparar el costo de ejecutar un entorno de infraestructura completo o una carga de trabajo específica en las instalaciones con el costo de hacerlo en AWS. 

* Para presupuestar y desarrollar el caso de negocio para migrar a la nube. 

La calculadora de costo total de propiedad de AWS es una herramienta que puede utilizar para comprar una implentación física con su equivalente en la nube de AWS, todo con el fin de justificar una solución de implementación óptima

## Consideraciones sobre el costo total de propiedad

![alt text](../imagenes/image.png)

Es muy importante evaluar con precisión los costos reales de ambas opciones, con una implementación física, la mayoría de los costos son iniciales. En la nube, los precios son de pago por uso sin pagos iniciales ni compromisos a largo plazo.  

ejemplo
![alt text](../imagenes/image2.png)

Recuerde que la solución física incluye más categorías y requiere una inversión inicial en términos de dinero y tiempo, además, sigue generando costos, independientemente de si la capacidad se utiliza o no. En contraste, la solución de AWS se aprovisiona según sea necesario, y los recursos se retiran cuando ya no los necesita lo cual se traduce a **costos generales más bajos**. 

### calculadora de costo mensual de AWS
Es la segunda herramienta de precios que ofrece AWS para obtener transparencia sobre los precios de la implementación. Puede usarla para: 

* Permite calcular el costo mensual de AWS.
* Identificar oportunidades para reducir los costos mensuales.  
* Modelar soluciones antes de construirlas. 
* Explorar puntos de precio y los cálculos por debajo de sus estimaciones. 
* Encuentre los tipos de instancias disponibles y condiciones contractuales que se ajustan a sus necesidades.

Puede usarse para agregar, modificar y eliminar servicios y, así, recalcular automáticamente el cargo mensual estimado. La calculadora incorpora los precios de todos los servicios en todas las regiones. 

Acceso a la calculadora de precios de AWS: https://calculator.aws/#/

Existen dos herramientas llamadas la calculadora de costo total de propiedad y la calculadora de costo mensual que sirven para hacer comparacione con un servidor físico con comparación contra AWS y la otra sirve para simular los costos mensuales de los servicios de la nube respectivamente. Para ingresar a ellas hay que buscar en la página de AWS TCO calculator o Monthly calculator. 

### Consideraciones de beneficios adicionales

#### Beneficios duros

• Reducción del gasto en cómputo, almacenamiento, redes y seguridad

• Reducción de las compras de hardware y software (CapEx)

• Reducción en los costos operativos, respaldo y recuperación ante desastres

• Reducción del personal de operaciones

#### Beneficios blandos
•Reutilización de servicios y aplicaciones que permiten definir (y redefinir soluciones) utilizando el mismo servicio de nube

•Mejor productividad de los desarrolladores

•Aumente la satisfacción del cliente

•Procesos empresariales ágiles que puedan responder rápidamente a oportunidades nuevas y emergentes

•Aumentar el alcance global

### Mi resúmen
Para saber si un sistema físico o en la nube me es rentable debo conocer el costo total de propiedad que viene a ser una comparación justa de lo que necesito y poder ver cuales son los beneficios. AWS cuenta con una herramienta de calculadora de simulación para ver el equivalente a un sistema físico en AWS y fundamentar la respuesta de esto. Es importante tener en cuenta que obviamente tener un servidor físico cuenta con muchas más categorías que uno en la nube y en general pasar toda la infraestructura física a la nube hace ahorrar alrededor de 96% de costos. 

AWS también cuenta con otra herramienta que se llama el costo de mantenimiento mensual para simular el uso mensual de AWS y con ello tener una razón más para hacer uso de la nube o no. 

# Caso práctico: Costo total de propiedad. 

### contexto
Caso de DelaWare North, una empresa de gastronomías y hotelería. Atiende a más de 500 millones de clientes y 200 ubicacione sen el mundo y con ventas de 3000 millones anuales. 

### problema
El centro de datos en las instalaciones de la empresa estaba resultando demasiado costoso e ineficaz para respaldar las operaciones empresariales a nivel global. Tenían que actualizar constantemente sus equipos antiguos para poder implementar rápidamente nuevas soluciones que puedieran cumplir con los requisitos de los clientes y el director de informaicón declaró que Delaware North tenía que encontrar una mejor solución. 

### Solución
En 2013 Delaware North migró 50 sitios web a AWS como banco de pruebas. Realizó una evaluación para ver si podían trasladar todas sus cargas de trabajo a AWS y el proceso de evaluación se basó en 3 criterios: 

1. La solución en la nube necesitaba contar con un amplio conjunto de tecnologías que pueda cargar todas las cargas de trabajo empresariales de Delawasre North. Y brindar soporte para funciones críticas.  

2. Características de flexiblidad para modificar procesos de TI prinicipales y  así mejorar la eficiencia de reducir los costos. 

3. Cómo requisito financiero, se necesita comprobar un retorno de la inversión que les sea viable dejar atrás su entorno de centro de datos existente

![alt text](../imagenes/image3.png)

Al empezar a usar la nube se dieron cuenta que era más que suficiente para cumplir los requisitos técnicos de la empresa y ahorro alrededor de 3.5 millone sde dolares y su hardware de servidores en más de un 90%. El cambi físico más radical fue la eliminación de 205 servidores pues todo se trasladó a AWS y desde los seis meses desde el inicio de la migración a la nube. Delaware North notó los beneficios de la consodilación de su centro de datos, la conformidad con al seguridad, la recuperación de desastres y los tiempos más rápidos de implmentación para nuevos servicios.   