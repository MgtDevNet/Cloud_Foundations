## PRELIMINAR

# **Modulo de seguridad en la nube de AWS** 
Cuando la seguridad no se prioriza se pueden destruir años de esfuerzo en cuestión de minutos y por tanto perder una gran cantidad de dinero. Por ello, AWS proporciona herramientas y soporte necesarios para proteger los datos en todo momento al igual que orientación y documentación sobre cómo proteger mejor sus sitemas y aplicaciones. 

El siguiente módulo brinda una introducción a las herramientas y a los sistemas de seguridad de AWS. 

### **TEMAS**
- 1. Modelo de responsabilidad compartida de AWS. 
- 2. AWS Identity and Access Managment (IAM). 
- 3. Protección de una cuenta nueva de AWS. 
- 4. Protección de cuentas de AWS. 
- 5. Protección de datos en AWS. 
- 6 . Trabajo para garantizar la conformidad. 

### **Objetivos del módulo**
- Reconocer el modelo de responsabilidad compartida. 
- Identificar la responsabilidad del cliente y de AWS. 
- Identificar la responsablidad del cliente y de AWS. 
- Reconocer usuario, grupos y roles de IAM. 
- Describir los diferentes tipos de credenciales de seguridad en IAM. 
- Identificar los pasos para rpoteer una nueva cuenta de AWS. 
- Explorar los usuarios y los grupos de IAM. 
- Reconocer cómo proteger los datos de AWS. 
- Reconocer los programas de conformidad de AWS. 


# **SECCIÓN 1: MODELO DE RESPONSABILIDAD COMPARTIDA DE AWS**
La seguridad y la conformidad son una responsablidad compartida entre AWS y los clientes. Este modelo de responsablidad compartida indica de qué aspectos de la seguridad de ocuparán AWS y los clientes respectivamente. 

![alt text](image.png)

Podemos decir que AWS es responsable de la seguridad en la nube: todo lo relacionado con la implmentación física cómo instalaciones y sistemas. Además, opera, administra y controla la capa de virtualización de software, los componentes de hardware e infraestructura global que son la seguridad física de las instalaciones en las que operan los servicios de AWS, así como también es responsable de proteger la infraestructura, la cual incluye hardware, software, redes e instalaciones, que ejecutan los servicios en la nube de AWS    

De acuerdo con el modelo, los clientes son responsables de la seguridad dentro de la nube, es decir, de su plataforma, acplicaciones, identidad y acceso a la misma, configuración del SO, la red y el firewall. Por ejemplo, tenga en cuenta el uso del servicio Amazon EC2. 

AWS proporciona las herramientas necersarias para proteger sus aplicaciones y datos, sin embargo, es su responsablidad usar estas herramientas para proteger sus datos y aplicaciones. 

## **Responsablidades de AWS: Seguridad de la  nube**
- Responsable de la seguridad física de los centros de datos y de proteger la infraestructura global en la que se ejecutan todos los servicios que ofrece la nube teniendo en cuenta que esta infraestructura global incluye las regiones, las zonas de disponibilidad y las ubicaciones de borde de AWS. 

- AWS es responsable de la infraestructura física que contiene sus recursos incluida la redundancia y la detección de intrusiones. 

- También es responsable de ofrecer infraestructura para que pueda aprovechar los servicios de cómputo, almacenamiento, bases de datos, y redes, entre otros servicios disponibles.  

- AWS asegura que la infraestructura de virtualización brinde aislamiento entre las cargas de trabajo de los clientes, por ejemplo, que las instancias EC2 de un cliente estén aisladas de los entornos informáticos de otro cliente. 

## **Responsabilidades del cliente. Seguridad en la nube**
- El cliente es reponsable de que todo lo que implemente cuando usa los servicios de AWS. Los pasos de seguridad específicos que deba realizar dependerán de los servicios que utilice y de la complejidad de sus propias aplicaciones. Por ejemplo, si usa el servicio EC2, se tiene que encargar de proteger el sistema operativo que ejecute en las instancias EC2 incluidos los parches y mantenimientos del mismo (por ejemplo si usa alguna distribución de linux que pueden tener ciertas vulnerabilidades). 

- Es responsable de proteger las aplicaciones y configurar grupos de seguridad y ajustes de red de forma adecuada. También debe administrar la seguridad de sus datos de AWS. Cuando usa los servicios de AWS, conserva el control absoluto sobre los datos. 

Es importante considerar qué datos decidirá almacenar en la nube de AWS, que servicios tendrán que usar los datos y en que ubicaciones geográficas se almacenarán. Como cliente, puede cifrar sus datos en tránsito y taambién en reposo. 

## **Características del servicio y responsabilidad en materia de seguridad**

![alt text](image-1.png)
![alt text](image-2.png)

Recordemos que la infraestructura como servicio (IaaS) se refiere a los servicios en los que se mantiene el control y la administracón de la mayor parte del sistema. Amazon EC2 es un ejemplo de servicio que podría clasificarse como IaaS ya que ofrece un servidor virtualizado sobre el cual tiene control total de la admnistración y es muy similar a cómo lo administraría si se tratara de un servidor físico en sus instalaciones física y su centro de datos. En las instancias de EC2, usted administra el sistema operativo y decide que software desea instalar pues con la IaaS conserva un alto nivel de control pero como resultado tiene más responsabilidad sobre la seguridad de los recursos que crea y administra. 

Plataforma como servicio (PaaS) se refiere a los servicios que usan la infrastructura pero en los casos donde esa infraestructrura está en gran medida oculta y la administra el proveedor de la nube. PaaS elimina la necesidad de administrar la infraestructura y en su lugar puede centrarse en el código y en la implementación de las aplicaciones. Los servicios de AWS, como Amazon RDS (Relational Database Service) puede clasificarse como PaaS, ya que AWS opera y actualiza los servidores y el sistema opeativo, y automatiza las copias de seguridad (Backups), no tiene que preocuparse por adquirir recursos, planificar la capacidad, mantener el software ni aplicar parches, solo tiene que acceder a los puntos de enlace para almacenar y recuperar datos.  

Software como servicio (SaaS) se refiere a los servicios de proporcionan una solución completa de software lista para usar. El software está alojado de forma centralizada, y el cliente no necesita administrar la infraestructura quee admite el servicio. Algunos servicios como AWS Truested Advisor y AWS Shield, pueden clasificarse como SaaS, el modelo de pago por los servicios de Saas suele ser de suscripción o de pago por uso. 