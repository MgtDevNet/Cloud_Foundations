# Sección 5: Proteccióni de datos AWS 

## Cifrado de datos en reposo
El cifrado es una herramienta esencial para proteger los datos. El cifrado toma datos legibles y los codifica de forma que quien no tenga acceso a la clave secreta que se utilizó para codificarlos no pueda leerlos. Aunque un atacante obtenga acceso a sus datos, no podrá entenderlos.

- El crifrado codifica los datos con una nueva clave secreta, lo que hace que sean ilegibles. 
    - Solo aquellos que tienen la clave secreta pueden descoficiar los datos. 
    - AWS KMS puede administrar sus claves secretas. 

- AWs admite el crifrado de datos en reposo. 
    - Datos en reposo = datos almacenados físicamente (en disco o en cinta). 
    - Puede cifrar los datos almacenados en cualquier servicio compatible con AWS KMS, como los siguientes: 
        - Amazon S3. 
        - Amazon EBS. 
        - Amazon Elastic File System. 
        - Bases de datos admnistradas de Amazon RDS. 

## Cifrado de datos en tránsito
Los datos en tránsito son aquellos q ue se trasladan a través de internet 
- Cifrado de datos en tránsito (datos que migran a través de una red). 
    - Transport Layer Security (TLS), anteriormente SSL, es un protocolo estándar abierto que usa el cifrado AES-256. 
    - AWS Certificate Manager ofrece una forma de administrar, implementar y renovar certificados TLS o SSL. 
- HTTP seguro (HTTPS) crea un túnel seguro. 
    - Utiliza TLS o SSL para el intercambio didireccional de datos. 
- Los servicios de AWS admiten el cifrado de datos en tránsito. 

![alt text](image-15.png)

Ej 1. Una instancia de EC" tiene archivos compartidos con Amazon EFS. Todo el tráfico de datos entre la instancia y Amazon EFS se cifra mediante TLS o SSL. 

Ej 2. Se muestra el uso de AWS Storage Gateway, un servicio de almacenamiento en la nube híbrido de acceso en las instalaciones al almacenamiento en la nube de AWS. Storage Gateway está conectado a través de internet con Amazon S3 a través de internet y la conexión cifra los datos en tránsito. 

## Protección de buckets y objetos de Amazon S3. 
- Los buckets y objetos de S3 recientemente creados son privados y están protegidos de forma predeterminada. 

- Cuando los casos de uso requieren compartir objetos de datos en Amazon S3: 
    - Es fundamental admnistrar y controlar el acceso a los datos. 
    - siga los permisos que siguen el principio de privilegio mínimo y considere la posiblidad de utilizar el cifrado de Amazon S3.

- Entre las herramientas y opciones para controlar el acceso a los datos de S3 se incluyen estas: 

    - Característica de Amazon S3 Block Public Access. 
    - Políticas de IAM: son una buena opción cuando el usuario puede autenticarse con IAM. 
    - Políticas de buckets. 
    - Listas de control de acceso: son un mecanismo de control de acceso heredado. 

- Comprobación de permisos del bucket AWS Trusted Advisor: es una carcterística gratuita. 

##### Bucket de S3

Un **bucket** es un contenedor en el que se almacenan los objetos (archivos) en Amazon S3: S3 es el servicio, el bucket es el contenedor y los objetos son los archivos que se guardan en él. Cada bucket tiene un nombre único en todo el mundo, se crea en una región elegida por el usuario y ofrece una capacidad prácticamente ilimitada, con objetos de hasta 5 TB cada uno. Cada objeto está formado por el archivo, sus metadatos y una clave (key), que es su nombre completo, por ejemplo `fotos/2026/viaje.jpg`; la estructura es plana, por lo que las "carpetas" que muestra la consola son en realidad parte de la clave. Los buckets son privados por defecto, y el acceso a su contenido se concede mediante políticas de IAM o políticas de bucket (políticas basadas en recursos). Se accede a ellos por Internet, a través de una URL o de la API. Por ejemplo, una aplicación puede crear el bucket `miapp-fotos-usuarios` para guardar las fotos que suben sus usuarios con claves como `usuarios/123/perfil.jpg`.
