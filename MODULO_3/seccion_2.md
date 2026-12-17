# Servicios de AWS y sus categorías 

AWS ofrece un amplio conjunto de productos basados en la nube a nivel mundial que se pueden usar como bloques de creación para las arquitecturas de la nube comunes.

## Servicios básicos

La infraestructura global de AWS se puede dividir en tres elementos: 

* 1. Regiones. 
* 2. Zonas de disponibilidad. 
* 3. Ubicaciones de borde

Esta infraestructura proporciona la plataforma para un amplio conjunto de servicios que se prestan como una utilidad bajo demanda que está disponible en segundos con el sistema de pagos. 

![alt text](imagenes/image-5.png)

## Categorías de servicios de AWS

AWS ofrece un amplio conjunto de servicios basados en la nube y existen 23 categorías de productos o servicios diferentes, y cada categoría consta de uno o más servicios (en el curso solo se presentan los principales). 

![alt text](imagenes/image-6.png)

Las encerradas en recuadros grises son las que se verán en este curso y son las más básicas para introducirse a AWS:  

### Categoría de servicio de almacenamiento

![alt text](imagenes/image-7.png)

#### Servicios de almacenamiento de AWS
##### **Amazon Simple Storage Service (Amazon S3).**
Servicio de almacenamiento de objetos que ofrece escalabilidad, disponiblidad de datos, seguridad y rendimiento. Guarda archivos completos (objetos) dentro de buckets, y se accede a ellos por Internet (HTTP o API). No se "monta" como un disco. Su capacidad es prácticamente ilimitada.

Casos de uso:

* Las fotos y videos que suben los usuarios de una app
* Los archivos de un sitio web estático (HTML, CSS, imágenes)
* Un data lake con datos para análisis
* Backups de uso frecuente

##### **Amazon Elastic Block Store (Amazon EBS).**
Que es almacenamiento en bloque de alto rendimiento para utilizarse en Amazon EC2 en cargas de trabajo que hacen uso intensivo de transacciones y de rendimiento.  

Es un disco duro virtual que se conecta a una instancia EC2. Funciona igual que el disco de tu computador: ahí va el sistema operativo y se instalan programas.

Normalmente se conecta a una sola instancia y vive en una AZ.
Es muy rápido, ideal para lecturas y escrituras constantes.

Casos de uso:

* El disco del sistema operativo de una instancia EC2
* Una base de datos instalada en EC2 (MySQL, Oracle), con muchas transacciones por segundo

##### **Amazon Elastic File System (Amazon EFS).**
Este servicio de almacenamiento ofrece un sistema de archivo elástico de Network File System, también conocido como NFS, elástico, escalable y completamente administrado, para su uso con los servicios en la nube de AWS y los recursos en las intalaciones.  

Es una carpeta compartida en red (NFS) que muchas instancias EC2 pueden usar al mismo tiempo, incluso desde distintas AZ. Crece y se reduce sola según lo que guardes.

Casos de uso:

* Varios servidores web que deben leer los mismos archivos (por ejemplo, un sitio de WordPress con varias instancias)
* Carpetas compartidas para equipos de trabajo
* Procesamiento de datos donde varias máquinas trabajan sobre los mismos archivos

##### **Amazon S3 Glacier.**
Una clase de almacenamiento en lanube de AWS S3 seguro, duradero y de muy bajo costo par archivar datos y realizar copias de seguridad a largo plazo.  

Son clases de almacenamiento de S3 para datos que casi nunca se consultan pero que hay que conservar. Es muy barato, pero recuperar los datos puede tardar de minutos a horas, según la opción.

Casos de uso:

* Registros médicos, financieros o legales que se deben guardar por años por regulación
* Backups históricos
* Reemplazar las cintas magnéticas de respaldo


Para el examen:

"Disco para una instancia EC2" → EBS.
"Sistema de archivos compartido entre varias instancias" → EFS.
"Almacenamiento de objetos, sitio web estático, escalable" → S3.
"Archivo de largo plazo y bajo costo" → Glacier.

##### Cómo diferenciar los servicios de almacenamiento

| Servicio | Tipo | Si necesitas… | Palabras clave en el examen |
|---|---|---|---|
| **Amazon S3** | Objetos | Guardar archivos en buckets, con capacidad prácticamente ilimitada y acceso por Internet | Objetos, buckets, sitio web estático, escalable, data lake |
| **Amazon EBS** | Bloques | Un disco para una instancia EC2 (sistema operativo, programas, bases de datos) | Almacenamiento en bloques, volumen, disco para EC2 |
| **Amazon EFS** | Archivos | Un sistema de archivos compartido por varias instancias EC2 al mismo tiempo | NFS, sistema de archivos compartido, elástico |
| **Amazon S3 Glacier** | Archivo (objetos) | Guardar datos por años a muy bajo costo, aunque casi nunca se consulten | Archivo a largo plazo, bajo costo, copias de seguridad, recuperación lenta |

### Categoría de servicios de informática

![alt text](imagenes/image-8.png)

##### **Amazon EC2**
Proporciona capacidad de cómputo de tamaño ajustable en forma de máquinas virtuales (instancias) en la nube. El usuario elige el sistema operativo, la CPU, la memoria y el almacenamiento, y administra todo lo que instala en ellas (IaaS).
- **Caso de uso:** alojar un servidor web, una aplicación empresarial o una base de datos propia.

##### **Amazon EC2 Auto Scaling**
Permite agregar o eliminar automáticamente instancias EC2 de acuerdo con las condiciones que se definan (por ejemplo, el uso de CPU), para tener la capacidad justa según la demanda.
- **Caso de uso:** una tienda en línea que aumenta sus servidores durante el Black Friday y los reduce después.

##### **Amazon Elastic Container Service (Amazon ECS)**
Servicio de orquestación de contenedores, altamente escalable y de gran rendimiento, compatible con contenedores Docker. Permite ejecutar y administrar aplicaciones en contenedores.
- **Caso de uso:** una aplicación dividida en microservicios (pagos, usuarios, catálogo), cada uno en su propio contenedor.

##### **Amazon Elastic Container Registry (Amazon ECR)**
Registro de contenedores Docker completamente administrado que facilita a los desarrolladores el almacenamiento, la administración y la implementación de imágenes de contenedores.
- **Caso de uso:** guardar las imágenes de una aplicación para que ECS o EKS las descarguen y las ejecuten.

##### **AWS Elastic Beanstalk**
Servicio para implementar y escalar aplicaciones y servicios web en servidores conocidos, como Apache y Microsoft Internet Information Services (IIS). El usuario sube su código y AWS se encarga automáticamente del aprovisionamiento, el balanceo de carga, el escalado y el monitoreo (PaaS).
- **Caso de uso:** un desarrollador que quiere publicar su aplicación web sin configurar servidores.

##### **AWS Lambda**
Permite ejecutar código sin aprovisionar ni administrar servidores (serverless). El código se ejecuta en respuesta a eventos y solo se paga por el tiempo de cómputo utilizado; no hay cargos cuando el código no se está ejecutando.
- **Caso de uso:** redimensionar automáticamente una imagenes/imagen cada vez que se sube a Amazon S3.

##### **Amazon Elastic Kubernetes Service (Amazon EKS)**
Facilita la implementación, la administración y el escalado de aplicaciones en contenedores que utilizan Kubernetes en AWS, sin tener que administrar el plano de control de Kubernetes.
- **Caso de uso:** una empresa que ya usa Kubernetes y quiere llevar sus aplicaciones a la nube.

##### **AWS Fargate**
Motor de cómputo para Amazon ECS y Amazon EKS que permite ejecutar contenedores sin tener que administrar servidores ni clústeres.
- **Caso de uso:** ejecutar contenedores sin preocuparse por las instancias EC2 que los soportan.



##### Cómo diferenciar los servicios de informática

| Servicio | Tipo | Si necesitas… | Palabras clave en el examen |
|---|---|---|---|
| **Amazon EC2** | Máquinas virtuales (IaaS) | Un servidor virtual con control total del sistema operativo y el software | Instancias, máquina virtual, capacidad de cómputo ajustable |
| **Amazon EC2 Auto Scaling** | Escalado | Agregar o eliminar instancias EC2 automáticamente según la demanda | Escalar automáticamente, picos de demanda |
| **AWS Elastic Beanstalk** | Plataforma (PaaS) | Subir tu código web y que AWS administre la infraestructura | Implementar aplicaciones web, sin administrar servidores, Apache, IIS |
| **AWS Lambda** | Sin servidor (serverless) | Ejecutar código en respuesta a eventos, pagando solo mientras se ejecuta | Serverless, eventos, sin aprovisionar servidores |
| **Amazon ECS** | Contenedores | Ejecutar y orquestar contenedores Docker | Contenedores, Docker, microservicios |
| **Amazon EKS** | Contenedores (Kubernetes) | Ejecutar aplicaciones en contenedores con Kubernetes | Kubernetes |
| **AWS Fargate** | Contenedores sin servidor | Ejecutar contenedores sin administrar servidores ni clústeres (con ECS o EKS) | Contenedores sin servidores, sin clústeres |
| **Amazon ECR** | Registro de contenedores | Almacenar y administrar imágenes de contenedores Docker | Imágenes de contenedores, registro |

##### Integración entre servicios
Los servicios de AWS están diseñados para combinarse, y una arquitectura normalmente usa varios a la vez. Por ejemplo, una instancia de Amazon EC2 aporta la capacidad de cómputo (CPU y memoria), pero su disco es un volumen de Amazon EBS, donde se guardan el sistema operativo, los programas y los archivos de trabajo, como en un computador normal. Cuando se necesita almacenar grandes cantidades de archivos, conservarlos aunque se elimine la instancia o servirlos por Internet, se integra Amazon S3; si varias instancias deben compartir los mismos archivos, se usa Amazon EFS. Un ejemplo es una aplicación tipo Instagram: la aplicación web se ejecuta en EC2, con su sistema operativo y su código en EBS; las fotos que suben los usuarios se guardan en S3; los datos de usuarios, comentarios y "me gusta" se almacenan en una base de datos de Amazon RDS; y un rol de IAM permite que la instancia acceda a S3 de forma segura.

### Categoría de servicios de base de datos

![alt text](imagenes/image-9.png)

##### **Amazon Relational Database Service (Amazon RDS)**
Servicio de base de datos relacional en la nube, escalable y fácil de configurar y operar. Proporciona capacidad ajustable y automatiza tareas administrativas que requieren mucho tiempo, como el aprovisionamiento de hardware, la configuración de la base de datos, la aplicación de parches y la creación de copias de seguridad. Es compatible con motores como MySQL, PostgreSQL, MariaDB, Oracle y SQL Server.
- **Caso de uso:** la base de datos de una tienda en línea con clientes, productos y pedidos relacionados entre sí.

##### **Amazon Aurora**
Base de datos relacional completamente administrada (forma parte de Amazon RDS), compatible con MySQL y PostgreSQL. Es hasta cinco veces más rápida que las bases de datos MySQL estándar y hasta tres veces más rápida que las bases de datos PostgreSQL estándar, con alta disponibilidad gracias a que replica los datos en varias zonas de disponibilidad.
- **Caso de uso:** una aplicación empresarial que usa MySQL y necesita más rendimiento y disponibilidad sin cambiar su código.

##### **Amazon Redshift**
Almacén de datos (data warehouse) que permite ejecutar consultas de análisis sobre petabytes de datos almacenados localmente en Amazon Redshift, y también directamente sobre datos almacenados en Amazon S3. Ofrece un rendimiento rápido a cualquier escala.
- **Caso de uso:** analizar años de ventas de una empresa para generar reportes e indicadores de negocio (inteligencia de negocios).

##### **Amazon DynamoDB**
Base de datos NoSQL de documentos y clave-valor, completamente administrada, que ofrece un rendimiento de milisegundos de un solo dígito a cualquier escala. Incluye seguridad, copias de seguridad y restauración integradas, y almacenamiento en caché en memoria.
- **Caso de uso:** guardar el carrito de compras o las sesiones de millones de usuarios de una app móvil, o las puntuaciones de un videojuego en línea. 

##### Cómo diferenciar los servicios de base de datos

| Servicio | Tipo | Si necesitas… | Palabras clave en el examen |
|---|---|---|---|
| **Amazon RDS** | Relacional (SQL) | Una base de datos relacional administrada (MySQL, PostgreSQL, MariaDB, Oracle, SQL Server) | Relacional, SQL, transacciones, administrada |
| **Amazon Aurora** | Relacional (SQL) | Una base de datos compatible con MySQL o PostgreSQL con más rendimiento y disponibilidad | Compatible con MySQL/PostgreSQL, hasta 5 veces más rápida |
| **Amazon Redshift** | Almacén de datos | Analizar grandes volúmenes de datos históricos | Análisis, data warehouse, petabytes, inteligencia de negocios |
| **Amazon DynamoDB** | NoSQL | Una base de datos clave-valor o de documentos, muy rápida y a cualquier escala | NoSQL, clave-valor, milisegundos de un solo dígito |


### Categoría de servicio de redes y entrega de contenido

![alt text](imagenes/image-10.png)

##### **Amazon Virtual Private Cloud (Amazon VPC)**
Permite aprovisionar secciones aisladas lógicamente de la nube de AWS para lanzar recursos en una red virtual que el usuario define. Se controlan los rangos de direcciones IP, las subredes (públicas y privadas), las tablas de rutas y los gateways.
- **Caso de uso:** poner los servidores web en una subred pública y la base de datos en una subred privada, sin acceso directo desde Internet.

##### **Elastic Load Balancing (ELB)**
Distribuye automáticamente el tráfico entrante de las aplicaciones entre varios destinos, como instancias de Amazon EC2, contenedores, direcciones IP y funciones de AWS Lambda. Mejora la disponibilidad, porque envía el tráfico solo a los destinos que están en buen estado.
- **Caso de uso:** repartir las visitas de una tienda en línea entre varias instancias EC2 ubicadas en distintas zonas de disponibilidad.

##### **Amazon CloudFront**
Red de entrega de contenido (CDN) rápida que lleva datos, videos, aplicaciones e interfaces de programación de aplicaciones (API) de manera segura a clientes de todo el mundo, con baja latencia y altas velocidades de transferencia. Usa las ubicaciones de borde para guardar copias del contenido cerca de los usuarios.
- **Caso de uso:** una plataforma de videos que quiere que sus usuarios en Colombia, España y Japón vean el contenido rápido.

##### **AWS Transit Gateway**
Permite conectar las nubes virtuales privadas (VPC) y las redes en las instalaciones a un único gateway central, con administración centralizada. Evita tener que crear muchas conexiones individuales entre cada red.
- **Caso de uso:** una empresa con 20 VPC y varias oficinas que quiere interconectarlas todas desde un solo punto.

##### **Amazon Route 53**
Servicio web de sistema de nombres de dominio (DNS), escalable y en la nube, diseñado para dirigir a los usuarios finales a las aplicaciones de Internet de forma confiable. Traduce nombres de dominio (como www.ejemplo.com) en las direcciones IP numéricas que los equipos usan para conectarse entre sí.
- **Caso de uso:** registrar el dominio de una empresa y dirigirlo a su aplicación alojada en AWS.

##### **AWS Direct Connect**
Permite establecer una conexión de red privada y dedicada desde un centro de datos u oficina hasta AWS, sin pasar por Internet. Puede reducir significativamente los costos de red, aumentar el rendimiento del ancho de banda y ofrecer una conexión más estable.
- **Caso de uso:** un banco que transfiere grandes volúmenes de datos a diario entre su data center y AWS.

##### **AWS VPN**
Proporciona un túnel privado y cifrado a través de Internet, desde una red o un dispositivo hasta la red global de AWS.
- **Caso de uso:** conectar de forma segura la red de una oficina con su VPC, o permitir que empleados remotos accedan a recursos privados.

### **Categoría de servicios de seguridad, identidad y conformidad**

##### **AWS Identity and Access Management (IAM)**
Permite administrar el acceso a los servicios y recursos de AWS de forma segura. Con IAM se crean usuarios, grupos y roles, y se les asignan permisos mediante políticas, para definir quién puede hacer qué sobre cada recurso.
- **Caso de uso:** dar a un desarrollador permiso solo para usar EC2, o permitir que una instancia EC2 acceda a S3 mediante un rol.

##### **AWS Organizations**
Permite administrar de forma centralizada varias cuentas de AWS, agrupándolas en unidades organizativas (OU). Con las políticas de control de servicios (SCP) se restringen los servicios y acciones permitidos en las cuentas, y ofrece facturación consolidada.
- **Caso de uso:** una empresa con cuentas separadas para desarrollo, pruebas y producción que quiere prohibir ciertos servicios en todas ellas y recibir una sola factura.

##### **Amazon Cognito**
Permite agregar registro, inicio de sesión (autenticación) y control de acceso de usuarios a aplicaciones web y móviles. Admite el inicio de sesión con proveedores externos como Google, Facebook o Apple.
- **Caso de uso:** una app móvil en la que los usuarios se registran con su correo o inician sesión con su cuenta de Google.

##### **AWS Artifact**
Brinda acceso bajo demanda a los informes de seguridad y conformidad de AWS (como ISO, SOC y PCI) y a determinados acuerdos en línea.
- **Caso de uso:** una empresa que debe demostrar ante un auditor que la infraestructura de AWS cumple con normas de seguridad.

##### **AWS Key Management Service (AWS KMS)**
Permite crear y administrar claves de cifrado, y controlar su uso en una amplia gama de servicios de AWS y en las aplicaciones propias.
- **Caso de uso:** cifrar los datos almacenados en S3, EBS o RDS con claves controladas por la empresa.

##### **AWS Shield**
Servicio administrado de protección contra ataques de denegación de servicio distribuida (DDoS) para las aplicaciones que se ejecutan en AWS. Tiene dos niveles: Shield Standard, incluido sin costo adicional, y Shield Advanced, de pago, con protección y soporte adicionales.
- **Caso de uso:** proteger una tienda en línea de ataques que intentan saturarla con tráfico falso para dejarla fuera de servicio.


### Categoría de servicios de administración de costos de AWS
![alt text](imagenes/image-11.png)

##### **Informe de uso y costo de AWS (AWS Cost and Usage Report)**
Contiene el conjunto más completo de datos disponibles sobre el costo y el uso de AWS, e incluye metadatos adicionales sobre los servicios, los precios y las reservas. Los datos se pueden descargar y analizar con otras herramientas.
- **Caso de uso:** el área financiera de una empresa que necesita el detalle hora a hora del gasto de cada servicio para hacer sus propios análisis.

##### **AWS Budgets (Presupuestos de AWS)**
Permite definir presupuestos personalizados que envían una alerta cuando los costos o el uso superan, o se prevé que superarán, el importe presupuestado.
- **Caso de uso:** recibir un correo cuando el gasto del mes supere los 100 dólares.

##### **AWS Cost Explorer**
Interfaz fácil de usar para visualizar, comprender y administrar los costos y el uso de AWS a lo largo del tiempo, mediante gráficas y filtros. También permite prever costos futuros.
- **Caso de uso:** ver en una gráfica cuánto se gastó en EC2 cada mes del último año y qué servicio cuesta más.

##### Cómo diferenciar los servicios de administración de costos

| Servicio | Si necesitas… | Palabras clave en el examen |
|---|---|---|
| **AWS Cost and Usage Report** | El detalle más completo del costo y el uso para analizarlo | Conjunto más completo de datos, informe detallado |
| **AWS Budgets** | Alertas cuando el gasto supere un límite | Presupuesto, alertas, umbral |
| **AWS Cost Explorer** | Visualizar y analizar costos a lo largo del tiempo | Gráficas, tendencias, visualizar costos |

### Categoría de servicios de administración y gobernanza
![alt text](imagenes/image-12.png)

##### **Consola de administración de AWS (AWS Management Console)**
Interfaz de usuario basada en la web que permite acceder a la cuenta de AWS y administrar sus servicios de forma visual.
- **Caso de uso:** lanzar una instancia EC2 o crear un bucket de S3 haciendo clic, sin escribir comandos.

##### **AWS Config**
Servicio que ayuda a realizar un seguimiento del inventario de recursos y de los cambios en su configuración, y a evaluar si cumplen con las reglas definidas.
- **Caso de uso:** saber quién y cuándo se abrió un puerto en un Security Group, o detectar buckets de S3 que quedaron públicos.

##### **Amazon CloudWatch**
Permite monitorear recursos y aplicaciones mediante métricas, registros (logs) y alarmas.
- **Caso de uso:** crear una alarma que avise cuando el uso de CPU de una instancia EC2 supere el 80 %.

##### **AWS Auto Scaling**
Ofrece características que permiten escalar automáticamente varios recursos (como instancias EC2, tablas de DynamoDB, tareas de ECS y réplicas de Aurora) para satisfacer la demanda.
- **Caso de uso:** ajustar automáticamente la capacidad de toda una aplicación durante un pico de tráfico.

##### **Interfaz de línea de comandos de AWS (AWS CLI)**
Proporciona una herramienta unificada para administrar los servicios de AWS mediante comandos en una terminal, lo que permite automatizarlos con scripts.
- **Caso de uso:** crear 10 buckets de S3 o detener todas las instancias de un entorno con un script.

##### **AWS Trusted Advisor**
Herramienta en línea que revisa el entorno de AWS y da recomendaciones según las prácticas recomendadas, en cinco categorías: optimización de costos, rendimiento, seguridad, tolerancia a fallos y límites de servicio.
- **Caso de uso:** detectar instancias EC2 que casi no se usan (para ahorrar dinero) o puertos abiertos innecesariamente.

##### **AWS Well-Architected Tool**
Herramienta que ayuda a revisar y mejorar las cargas de trabajo comparándolas con el marco AWS Well-Architected Framework.
- **Caso de uso:** evaluar la arquitectura de una aplicación antes de ponerla en producción.

##### **AWS CloudTrail**
Realiza un seguimiento de la actividad de los usuarios y del uso de la API en las cuentas de AWS: registra quién hizo qué acción, cuándo y desde dónde.
- **Caso de uso:** investigar quién eliminó una instancia EC2 o una base de datos.


##### Cómo diferenciar los servicios de administración y gobernanza

| Servicio | Si necesitas… | Palabras clave en el examen |
|---|---|---|
| **AWS Management Console** | Administrar AWS desde una interfaz web | Interfaz web, gráfica |
| **AWS CLI** | Administrar AWS con comandos y automatizar con scripts | Línea de comandos, terminal, scripts |
| **AWS Config** | Inventario de recursos y seguimiento de cambios de configuración | Configuración, inventario, cumplimiento de reglas |
| **Amazon CloudWatch** | Monitorear métricas y crear alarmas | Monitoreo, métricas, alarmas, logs |
| **AWS CloudTrail** | Saber quién hizo qué acción en la cuenta | Auditoría, actividad de usuarios, llamadas a la API |
| **AWS Auto Scaling** | Escalar automáticamente varios tipos de recursos | Escalar varios recursos, demanda |
| **AWS Trusted Advisor** | Recomendaciones según las prácticas recomendadas | Optimización de costos, rendimiento, seguridad, tolerancia a fallos, límites de servicio |
| **AWS Well-Architected Tool** | Revisar una carga de trabajo contra el Well-Architected Framework | Revisar arquitectura, Well-Architected |