# Sección 1: Aspectos fundamentales de los precios. 

## Modelo de precios de AWS
Hay tres generadores fundamentales de costo con AWS: 

* 1. Informática: 
    * Se cobra por hora o sgundo. 
    * Varía en función del tipo de instancia. 

* 2. Almacenamiento: 
    * Normalmente se cobre por GB

* 3. Transferencia de datos: 
    * Los datos de salida suman y se cobran. 
    * Los datos de entrada son sin cargo (con algunas excepciones)
    * La transferencia de datos entre servicios dentro de la misma región también es gratis. 
    * Normalmente se cobra por GB. 
    * Este monto aparece en el extracto mensual como Transferencia saliente de datos de AWS. 

## ¿Cómo paga por AWS?
Aunque la cantidad de servicios ha aumentado drásticamente, la filosofía de precios no ha cambiado. Así, al final de cada mes: 

* paga por lo que utiliza.
* Puede usar o dejar de usar un servicio en cualquier momento.
* No se requieren contratos a largo plazo.
* Paga por la cantidad exacta de recursos que realmente utiliza con cada uno de los servicios.

Este modelo de precios utilitario implica que paga por lo que utiliza, paga menos cuanto utiliza más y paga incluso menos a medida que AWS crece. 

### Pagar por lo que utilice. 
En la creación de un centro de datos, hay una inversión grande de tiempo y dinero, pero al usar AWS solamente se paga por los servicios que usa sin grandes gastos iniciales. Puede reducir los costos operativos, por lo que ya no tendría que asignar valiosos recursos a la creación de una infraestructura costosa ahorrando la compra de servidores y la renta de instalaciones. Todos los servicios están disponibles bajo demanda además que no requieren pagos iniciales ni contratos a largo plazo. 

### Pagar menos si usa más.
Obtenga descuentos basados en el volumen: 
* Ahorre a medida que aumenta el uso. 
* Precios por niveles para servicios como : Amazon Simple Storage Service (Amazon S3), Amazon Elastic Block Store (Amazon EBS) o Amazon Elastic File System (Amazon EFS), cuanto más usa, menos pagará por GB. 
* Varios servicios de almacenamiento porporcionan menores costos según las necesidades. 

Nos podremos beneficiar de las economías de escala que permiten aumentar la adopción (más clientes implica adopción de la nube) y mantener los costos bajo control. A medida que la organización evolucione, AWS ofrece servicios que lo ayudan a cubrir sus necesidades, por ejemplo: 

    * Los servicios de almacenamiento permiten opciones que permiten reducir los precios según la frecuencia con la que accede a sus datos. Para optimizar el ahorro, puede elegir la combinación adecuada de soluciones de almacenamiento y mantener el rendimiento, seguridad y durabilidad. 

### Pagar aún menos a medida que AWS crece
A medida que AWS crece: 
* AWS se enfoca en reducir el costo de hacer negocios. 
* Esta práctica hace que AWS le transfiera los ahorros de las economías de escala. 
* Desde 2006, AWS ha bajado los precios 75 veces (hasta septiembre de 2019)
* Nuevos recursos de mejor rendimiento reemplazan a los recursos actuales sin cargos adicionales. 

### Precios personalizados
AWS tiene en cuenta que las necesidades de cada cliente son diferentes. Si ninguno de los modelos de precios de AWS se aplican a su proyecto se cuenta con precios personalizados disponibles para proyectos de gran volumen con requisitos únicos. 

### Capa gratuita de AWS
Para ayudar a los nuevos clientes de AWS a comenzar a utilizar la nube, AWS ofrece primero la capa gratuita durante un año como máximo. Permite adquiri experiencia práctica en la plataforma, productos y servicois de AWS sin cargo. Gratis durante 1 año para clientes nuevos. 

1. Regístrese para abrir una cuenta de AWS. 
2. Aprenda con tutoriales de 10 minutos. 
3. Comience a crear soluciones con AWS. 

El nuevo cliente puede ejcutar una microinstancia de T2 de Amazon EC2, S3 y EBS por almacenamiento y otros servicios. 

### Servicios sin cargo
AWS también ofrece servicios sin costo adicional, como Amazon VPC, AWS Elastic Beanstalk, Auto Scaling, AWS CloudFomation y AWS Identity and Acces Managment. 

No se aplican cargos por estos servicios, pero es posible que haya cargos asociados a los recursos que aprovisionan. 

por ejemplo: cuando se escalen automáticamente instancias EC2 adicionales, sea aplicarán cargos por dichas instancias, pero el servicio de Auto Scaling es gratuito

## Mi resúmen. 
Son tres cosas las que generan costos dentro de AWS y son los servicios de informática, almacenamiento y trasnferencia de datos. Además, la gran ventaja es que solo hay que pagar por lo que se utilice, incluso puede usar o dejar de usar servicios en medida que su empresa lo necesite, no requiere contratos y hay descuentos si cada vez usa más servicios o AWS va creciendo. En adición, si no se acopla a lo que necesita la nube le permite tener precios personalizados y para los nuevos clientes un año complemtamente gratis para prácticar y adaptarse a la nube. 