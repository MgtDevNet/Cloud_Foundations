# PRELIMINAR

## Módulo de seguridad en la nube de AWS
Cuando la seguridad no se prioriza, se pueden destruir años de esfuerzo en cuestión de minutos y, por tanto, perder una gran cantidad de dinero. Por ello, AWS proporciona las herramientas y el soporte necesarios para proteger los datos en todo momento, al igual que orientación y documentación sobre cómo proteger mejor sus sistemas y aplicaciones.

El siguiente módulo brinda una introducción a las herramientas y a los sistemas de seguridad de AWS.

### Temas
1. Modelo de responsabilidad compartida de AWS.
2. AWS Identity and Access Management (IAM).
3. Protección de una cuenta nueva de AWS.
4. Protección de cuentas de AWS.
5. Protección de datos en AWS.
6. Trabajo para garantizar la conformidad.

### Objetivos del módulo
- Reconocer el modelo de responsabilidad compartida.
- Identificar la responsabilidad del cliente y de AWS.
- Reconocer los usuarios, grupos y roles de IAM.
- Describir los diferentes tipos de credenciales de seguridad en IAM.
- Identificar los pasos para proteger una nueva cuenta de AWS.
- Explorar los usuarios y los grupos de IAM.
- Reconocer cómo proteger los datos en AWS.
- Reconocer los programas de conformidad de AWS.


# SECCIÓN 1: MODELO DE RESPONSABILIDAD COMPARTIDA DE AWS
La seguridad y la conformidad son una responsabilidad compartida entre AWS y los clientes. Este modelo de responsabilidad compartida indica de qué aspectos de la seguridad se ocuparán AWS y los clientes, respectivamente.

![alt text](image.png)

Podemos decir que AWS es responsable de la seguridad en la nube: todo lo relacionado con la implementación física, como instalaciones y sistemas. Además, opera, administra y controla la capa de virtualización de software, los componentes de hardware y la infraestructura global, que corresponden a la seguridad física de las instalaciones en las que operan los servicios de AWS. Asimismo, es responsable de proteger la infraestructura (hardware, software, redes e instalaciones) que ejecuta los servicios en la nube de AWS.

De acuerdo con el modelo, los clientes son responsables de la seguridad dentro de la nube; es decir, de su plataforma, sus aplicaciones, la identidad y el acceso a ellas, y la configuración del sistema operativo, la red y el firewall. Por ejemplo, tenga en cuenta el uso del servicio Amazon EC2.
El cliente es responsable del cifrado de los datos en reposo y los datos en tránsito. El cliente también debe asegurarse de que la red esté configurada para la seguridad y de que las credenciales de seguridad y los inicios de sesión se administren de forma segura. Además, el cliente es responsable de la configuración de los grupos de seguridad y de la configuración del sistema operativo que se ejecuta en las instancias informáticas que lanzan (incluidas las actualizaciones y los parches de seguridad). 

AWS proporciona las herramientas necesarias para proteger sus aplicaciones y datos; sin embargo, es su responsabilidad usar estas herramientas para protegerlos.

## Responsabilidades de AWS: seguridad de la nube
- Es responsable de la seguridad física de los centros de datos y de proteger la infraestructura global en la que se ejecutan todos los servicios que ofrece la nube, teniendo en cuenta que esta infraestructura global incluye las regiones, las zonas de disponibilidad y las ubicaciones de borde de AWS.

- AWS es responsable de la infraestructura física que contiene sus recursos, incluidas la redundancia y la detección de intrusiones.

- También es responsable de ofrecer infraestructura para que usted pueda aprovechar los servicios de cómputo, almacenamiento, bases de datos y redes, entre otros servicios disponibles.

- AWS asegura que la infraestructura de virtualización brinde aislamiento entre las cargas de trabajo de los clientes; por ejemplo, que las instancias EC2 de un cliente estén aisladas de los entornos informáticos de otro cliente.

## Responsabilidades del cliente: seguridad en la nube
- El cliente es responsable de todo lo que implemente cuando usa los servicios de AWS. Los pasos de seguridad específicos que deba realizar dependerán de los servicios que utilice y de la complejidad de sus propias aplicaciones. Por ejemplo, si usa el servicio EC2, debe encargarse de proteger el sistema operativo que ejecute en las instancias EC2, incluidos sus parches y su mantenimiento (por ejemplo, si usa alguna distribución de Linux que pueda tener ciertas vulnerabilidades).

- Es responsable de proteger las aplicaciones y de configurar los grupos de seguridad y los ajustes de red de forma adecuada. También debe administrar la seguridad de sus datos en AWS. Cuando usa los servicios de AWS, conserva el control absoluto sobre sus datos.

Es importante considerar qué datos decidirá almacenar en la nube de AWS, qué servicios tendrán que usar esos datos y en qué ubicaciones geográficas se almacenarán. Como cliente, puede cifrar sus datos en tránsito y también en reposo.

## Características del servicio y responsabilidad en materia de seguridad

![alt text](image-1.png)
![alt text](image-2.png)

Recordemos que la **infraestructura como servicio (IaaS)** se refiere a los servicios en los que usted mantiene el control y la administración de la mayor parte del sistema. Amazon EC2 es un ejemplo de servicio que podría clasificarse como IaaS, ya que ofrece un servidor virtualizado sobre el cual usted tiene control total de la administración, de forma muy similar a como lo administraría si se tratara de un servidor físico en sus propias instalaciones y su centro de datos. En las instancias de EC2, usted administra el sistema operativo y decide qué software desea instalar, pues con la IaaS conserva un alto nivel de control, pero, como resultado, tiene más responsabilidad sobre la seguridad de los recursos que crea y administra.

La **plataforma como servicio (PaaS)** se refiere a los servicios que usan la infraestructura, pero en los que esa infraestructura está en gran medida oculta y la administra el proveedor de la nube. Con PaaS ya no es necesario administrar la infraestructura y, en su lugar, usted puede centrarse en el código y en la implementación de las aplicaciones. Servicios de AWS como Amazon RDS (Relational Database Service) pueden clasificarse como PaaS, ya que AWS opera y actualiza los servidores y el sistema operativo, y automatiza las copias de seguridad (*backups*). Usted no tiene que preocuparse por adquirir recursos, planificar la capacidad, mantener el software ni aplicar parches; solo tiene que acceder a los puntos de enlace para almacenar y recuperar datos.

El **software como servicio (SaaS)** se refiere a los servicios que proporcionan una solución de software completa y lista para usar. El software está alojado de forma centralizada, y el cliente no necesita administrar la infraestructura que admite el servicio. Algunos servicios, como AWS Trusted Advisor y AWS Shield, pueden clasificarse como SaaS. El modelo de pago de los servicios SaaS suele ser por suscripción o de pago por uso.

![alt text](image-18.png)