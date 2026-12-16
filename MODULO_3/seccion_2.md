# Servicios de AWS y sus categorías 

AWS ofrece un amplio conjunto de productos basados en la nube a nivel mundial que se pueden usar como bloques de creación para las arquitecturas de la nube comunes.

## Servicios básicos

La infraestructura global de AWS se puede dividir en tres elementos: 

* 1. Regiones. 
* 2. Zonas de disponibilidad. 
* 3. Ubicaciones de borde

Esta infraestructura proporciona la plataforma para un amplio conjunto de servicios que se prestan como una utilidad bajo demanda que está disponible en segundos con el sistema de pagos. 

![alt text](image-5.png)

## Categorías de servicios de AWS

AWS ofrece un amplio conjunto de servicios basados en la nube y existen 23 categorías de productos o servicios diferentes, y cada categoría consta de uno o más servicios (en el curso solo se presentan los principales). 

![alt text](image-6.png)

Las encerradas en recuadros grises son las que se verán en este curso y son las más básicas para introducirse a AWS:  

### Categoría de servicio de almacenamiento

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