# Introdución
## Módulo 5: Redes y entrega de contenido

### Temas: 
- Conceptos básicos de las redes. 
- Amazon VPC. 
- Redes de VPC
- Seguridad de VPC. 
- Amazon Route 53
- Amazon CloudFront

### Objetivos del módulo: 
- Reconocer los conceptos básicos de redes. 
- Describir las redes virtuales en la nube con Amazon VPC
- Etiquetar un diagrama de red. 
- Diseñar una arquitectura básica de VPC. 
- Indicar los pasos para crear una VPC. 
- Indicar los pasos para crear una VPC. 
- Identificar los grupos de seguridad. 
- Crear su propia VPC y agregarle componentes adicionales para generar una red personalizada. 
- Identificar los aspectos fundamentales de Amazon Route 53. 
- Reconocer los beneficios de Amazon CloudFront.

# Sección 1: Conceptos básicos de redes
A continuación entenderemos el conepto básico para entender el funcionamiento de Amazon VPC. 

![alt text](image.png)

##### Conceptos básicos de redes

Una **red informática** es la conexión de dos o más equipos para que puedan comunicarse y compartir información, como computadores, servidores o impresoras que "hablan" entre sí. Para encontrarse, cada equipo tiene una **dirección IP**, que funciona como su dirección de residencia dentro de la red.

Una red se puede dividir lógicamente en **subredes**, es decir, en secciones más pequeñas, como dividir un edificio en pisos. Esto permite organizar los equipos por función o seguridad: por ejemplo, los servidores web en una subred y las bases de datos en otra, más protegida.

Para que los equipos se comuniquen se necesitan dispositivos de red:
- **Conmutador (switch):** conecta los equipos **dentro de una misma red**. Es como los pasillos de un piso, que comunican las oficinas entre sí.
- **Enrutador (router):** conecta **redes distintas** entre sí (por ejemplo, la red de una casa con Internet) y decide por qué camino enviar los datos. Es como la oficina de correos que lleva las cartas de un barrio a otro. 

![alt text](image-1.png)

Cada equipo de la red tien asignada una  única dirección de protocolo de Internet conocida como IP y es un número único que se asigna a un equipo para identificarlo inequívocamente. Una dirección IP es similar a un número de teléfono; tiene que ser única. El número IP se expresa como cuatro números decimales separados por puntos; los equipos convierten ese número decimal a formato binario para usarlo. 

Ejemplo: la dirección IP 192.0.2.0, cada uno de los cuatro números separados por puntos representa un máximo de 8 bits, lo cual significa que cada uno de los cuatro números puede estar comprendido entre 0 y 255. 

El total combinado de los cuatro números de una dirección IP es de 32 bits en formato binario. 

![alt text](image-2.png)



Una dirección IP de 32 bits se denomina dirección IPv4, pero también existen dirección IPv6 que usan 128 bits las cuales pueden atender a más dispositivos de usuario y se inventaron para compensar el hecho de que las direcciones IPv4 son escasas. Una dirección IPv6 se compone de ocho grupos de cuatro letras y números separados por dos puntos; cada uno de los ocho grupos separados por dos puntos de la dirección IPv6 representa 16 bits, lo cual implica que cada uno delos ocho grupos puede tener un valor comprendido entre 0 y ffff. El total combinado de los ocho grupos de una dirección IPv6 es de 128 bits en formato binario


![alt text](image-3.png)

##### CIDR (Classless Inter-Domain Routing)
El **direccionamiento entre dominios sin clases (CIDR)** es un método común para describir redes y grupos de direcciones IP consecutivas. Una dirección CIDR se escribe como la **primera dirección IP de la red**, seguida de una barra (`/`) y un número que indica **cuántos bits son fijos** (identifican la red). Los bits restantes son **flexibles** y se usan para asignar direcciones a los equipos dentro de esa red.

Ejemplo: en `192.0.2.0/24`, los primeros **24 bits son fijos** (es decir, los tres primeros números: `192.0.2`) y los otros **8 bits son flexibles** (el último número). Esto significa que la red tiene **256 direcciones IP** disponibles, que van de `192.0.2.0` a `192.0.2.255`.

Para calcular la cantidad de direcciones: **2^(32 − número después de la barra)**. Cuanto **mayor** es el número después de la barra, **más pequeña** es la red.

| CIDR | Bits fijos | Bits flexibles | Direcciones disponibles |
|---|---|---|---|
| `10.0.0.0/16` | 16 | 16 | 2^16 = 65 536 |
| `192.0.2.0/24` | 24 | 8 | 2^8 = 256 |
| `192.0.2.0/28` | 28 | 4 | 2^4 = 16 |
| `192.0.2.0/32` | 32 | 0 | 1 (una sola dirección) |
| `0.0.0.0/0` | 0 | 32 | Todas (representa "cualquier dirección", por ejemplo, Internet) |

![alt text](image-4.png)

##### Modelo OSI
El **modelo OSI** es un modelo conceptual que explica cómo viajan los datos a través de una red. Consta de **siete capas**, y muestra los protocolos y las direcciones comunes que se usan para enviar datos en cada una. Cada capa cumple una función y le pasa los datos a la siguiente. Este modelo sirve para comprender cómo ocurre la comunicación tanto en redes básicas como en la nube.

| Capa | Nombre | Qué hace | Ejemplos |
|---|---|---|---|
| 7 | **Aplicación** | Permite que las aplicaciones accedan a la red | HTTP(S), FTP, DNS |
| 6 | **Presentación** | Traduce, da formato y cifra los datos | ASCII, JPEG, cifrado |
| 5 | **Sesión** | Abre, mantiene y cierra la comunicación entre equipos | Sesiones (NetBIOS, RPC) |
| 4 | **Transporte** | Asegura que los datos lleguen completos y en orden | TCP, UDP |
| 3 | **Red** | Dirige los datos entre redes distintas | Direcciones IP, **enrutadores** |
| 2 | **Enlace de datos** | Transfiere datos dentro de una misma red | Direcciones MAC, **conmutadores** |
| 1 | **Física** | Transmite los bits por el medio físico | Cables, señales, fibra óptica |