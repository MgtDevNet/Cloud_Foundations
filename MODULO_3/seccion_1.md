# PRELIMINAR
## Información general sobre la infraestructura global de AWS

En este módulo se verán:

* La infraestructura global de AWS.
* Información general sobre los servicios de AWS y sus categorías.

### Objetivos del módulo
* Identificar las diferencias entre las regiones, las zonas de disponibilidad y las ubicaciones de borde de AWS.

* Identificar los servicios de AWS y sus categorías.

# SECCIÓN 1. Infraestructura global de AWS
* La infraestructura global de AWS se diseñó y se creó para ofrecer un entorno informático en la nube flexible, confiable, escalable y seguro, con un rendimiento de red global de alta calidad.

* En el mapa que aparece en https://aws.amazon.com/es/about-aws/global-infrastructure/regions_az/ se muestran las regiones de AWS actuales y otras que estarán disponibles próximamente.

![alt text](imagenes/image.png)

La imagenes/imagen muestra las 22 regiones actuales.

## Regiones en AWS
¿Qué son las regiones de AWS? Una región de AWS es una zona geográfica física con una o más zonas de disponibilidad; a su vez, cada zona de disponibilidad consta de uno o más centros de datos.

**La replicación de datos entre regiones la controla usted.** Para lograr tolerancia a errores y estabilidad, las regiones de AWS están aisladas entre sí. Los recursos de una región no se replican automáticamente en otras. Por tanto, cuando usted almacena datos en una región específica, estos no se replican fuera de ella. Es 100 % su responsabilidad replicar los datos entre regiones si su empresa o proyecto así lo requiere. Además, hay regiones que no están habilitadas por defecto y deben habilitarse manualmente para poder usarlas. Por tanto, **puede usar la consola de administración de AWS para habilitar o deshabilitar una región**.

Además, algunas regiones tienen acceso restringido. Por ejemplo, una cuenta de Amazon AWS China solo proporciona acceso a las regiones de Pekín y Ningxia. Asimismo, la región aislada **AWS GovCloud** está diseñada para permitir que los clientes y las agencias gubernamentales de EE. UU. trasladen cargas de trabajo confidenciales a la nube y cumplan sus requisitos específicos de conformidad normativa.

Por otro lado, **la comunicación entre regiones utiliza la infraestructura de red troncal de AWS.** La infraestructura de red troncal de AWS (*AWS global network backbone*) es la red privada de fibra óptica, de ultraalta velocidad y redundante, que interconecta sus regiones, zonas de disponibilidad, centros de datos y ubicaciones perimetrales en todo el mundo. Sirve como la "autopista" principal que permite mover grandes volúmenes de datos con baja latencia y sin depender exclusivamente de internet pública.

Características clave:

* Privada: es propiedad de AWS y la administra AWS, separada de internet pública.

* Redundante: tiene varios enlaces de fibra, de modo que, si uno falla, el tráfico sigue por otro (alta disponibilidad).

* Alta capacidad y baja latencia: está diseñada para mover grandes volúmenes de datos rápidamente.

* Más segura: el tráfico entre regiones de AWS viaja por esta red y se cifra al salir de las instalaciones físicas de AWS.

**Es la base física sobre la que funciona la infraestructura global de AWS (regiones → AZ → centros de datos, más las ubicaciones de borde).**

### Selección de una región
Hay algunos factores que se deben tener en cuenta al seleccionar la región o las regiones óptimas para almacenar datos y usar los servicios de AWS.

* **Gobernanza de datos y requisitos legales:** es fundamental tener en cuenta los requisitos normativos y de control de los datos al seleccionar una región de AWS. Hay leyes que obligan a que ciertos datos se ubiquen en zonas geográficas determinadas, lo que restringe las regiones en las que se puede ofrecer contenido para los servicios. Por ejemplo: la normativa de protección de datos de la Unión Europea.

* **Proximidad con los clientes (latencia):** es importante almacenar los datos en las regiones que estén lo más cerca posible de sus usuarios. Esto ayudará a reducir la latencia para los usuarios y los sistemas que intentan acceder a sus recursos de AWS. Para probar la latencia, puede utilizar un sitio web como https://www.cloudping.info/.

> **Nota:** la latencia es el tiempo que tarda un paquete de datos en ir desde tu dispositivo hasta un servidor y volver (ida y vuelta). Es el "retraso" de la comunicación.
>
> Unidad: se mide en milisegundos (ms). 1 ms = 0,001 segundos.
>
> ![alt text](imagenes/image-1.png)
>
> Cada fila es el tiempo de ida y vuelta desde tu ubicación actual hasta esa región de AWS. Cuanto menor, mejor.
>
> * us-east-1 (Virginia), 70 ms: la más baja; es decir, la región que mejor responde desde donde estás.
> * Canada Central (88 ms) y Ohio (89 ms): también son buenas.
> * California y Oregón (~125 ms): están más lejos, por lo que hay más retraso.
> * Europa (154–168 ms): más del doble que Virginia, porque los datos cruzan el Atlántico.

* **Servicios disponibles en la región:** otro factor importante es que no todos los servicios de AWS están disponibles en todas las regiones.

* **Costos:** el costo de ejecutar los servicios varía según la región que elija.

## Zonas de disponibilidad

![alt text](imagenes/image-2.png)

Región → Zonas de disponibilidad (AZ) → Centros de datos

* **Región:** área geográfica (por ejemplo, us-east-1, en Virginia).

* **Zona de disponibilidad:** uno o más centros de datos con energía, red y refrigeración independientes. Están físicamente separadas entre sí (a kilómetros de distancia), de modo que un desastre en una no afecte a las otras.

* Las AZ de una misma región están conectadas entre sí mediante enlaces privados de baja latencia.

* **Nombre:** una AZ se identifica con el nombre de la región más una letra; por ejemplo, us-east-1a o us-east-1b.

🎯 **Para el examen:** AWS recomienda desplegar en varias AZ para lograr alta disponibilidad: si una falla, la aplicación sigue funcionando en las otras.

Una región de AWS tiene varias ubicaciones aisladas que se denominan **zonas de disponibilidad**. Cada una de estas zonas ofrece la posibilidad de operar aplicaciones y bases de datos con una disponibilidad, una tolerancia a errores y una escalabilidad mayores que las que ofrecería un único centro de datos.

Cada zona de disponibilidad puede incluir varios centros de datos (normalmente tres) y, a escala completa, puede incluir cientos de miles de servidores. Las zonas de disponibilidad son particiones completamente aisladas de la infraestructura global de AWS.

Además, las zonas de disponibilidad tienen su propia infraestructura de energía y están separadas físicamente de las demás zonas por varios kilómetros. Aun así, están interconectadas mediante redes de baja latencia (alta velocidad) y de gran ancho de banda, a través de fibra dedicada y totalmente redundante (hay muchas conexiones de respaldo por si algunas fallan), lo que proporciona un alto rendimiento entre zonas de disponibilidad. Esta red permite la replicación sincrónica entre zonas de disponibilidad.

Las zonas de disponibilidad ayudan a crear aplicaciones de alta disponibilidad. Es decir, cuando una aplicación se divide entre varias zonas de disponibilidad, queda mejor aislada y protegida contra problemas como rayos, tornados, terremotos y mucho más.

Usted es responsable de seleccionar las zonas de disponibilidad donde se alojarán sus sistemas, ya que estos pueden abarcar varias zonas de disponibilidad.

Finalmente, para lograr una mayor resiliencia, AWS recomienda replicar en varias zonas de disponibilidad. Una mayor resiliencia significa una mayor capacidad del sistema para seguir funcionando o recuperarse pronto ante fallos o situaciones inesperadas. Debe diseñar sus sistemas para que resistan fallas temporales o prolongadas de las zonas de disponibilidad en caso de desastre.

## Centros de datos
La base de la infraestructura de AWS son los centros de datos. Los clientes no especifican un centro de datos para implementar sus recursos; el nivel más detallado que el cliente puede especificar es el de la zona de disponibilidad. Sin embargo, el centro de datos es el lugar donde se encuentran físicamente los datos.

Amazon opera centros de datos de alta disponibilidad con tecnología de vanguardia. Aunque es poco frecuente, pueden ocurrir errores que afecten la disponibilidad de las instancias (una instancia es un servidor virtual que se ejecuta en la infraestructura de AWS) que se encuentran en la misma ubicación.

Los centros de datos de AWS están diseñados de manera segura y teniendo en cuenta varios factores. Cada ubicación se evalúa para mitigar el riesgo ambiental. Además, están diseñados previendo posibles errores para garantizar la disponibilidad, y se hace una copia de seguridad de los componentes críticos del sistema en varias zonas de disponibilidad.

Para garantizar la capacidad, AWS monitorea constantemente el uso de los servicios con el fin de implementar infraestructura y respaldar la disponibilidad. Además, las ubicaciones de los centros de datos no se divulgan y todo acceso a ellos está restringido.

En caso de que se produzca un error, los procesos automatizados desvían los datos y el tráfico de las zonas afectadas.

AWS obtiene equipos de red personalizados de varios fabricantes de dispositivos originales, también conocidos como ODM. Estos diseñan y fabrican productos según las especificaciones de una segunda empresa, que luego les pone su propia marca para venderlos. Es decir, todo el hardware y el software que usa AWS es propio, lo que ayuda a evitar fraudes y ataques informáticos, e incluso resulta más barato.

## Puntos de presencia

![alt text](imagenes/image-3.png)

**Amazon CloudFront** es una red de entrega de contenido que se utiliza para distribuir contenido a los usuarios finales con el fin de reducir la latencia. **Amazon Route 53** es un servicio de sistema de nombres de dominio (DNS). Las solicitudes dirigidas a uno de estos servicios se enrutan automáticamente a la ubicación de borde más cercana para reducir la latencia.

Los puntos de presencia de AWS se encuentran en la mayoría de las ciudades principales de unos 30 países de todo el mundo, para ofrecer una mejor experiencia de usuario casi en tiempo real. Los puntos de presencia miden continuamente la conectividad a internet, el rendimiento y la capacidad informática para encontrar la mejor forma de dirigir las solicitudes de tráfico. Muchos servicios de AWS los utilizan, como Amazon CloudFront, Amazon Route 53, AWS Shield y AWS Web Application Firewall.

Las cachés de borde regionales se usan de forma predeterminada con Amazon CloudFront. Almacenan el contenido al que no se accede con la frecuencia suficiente para permanecer en una ubicación de borde, lo que evita tener que recuperarlo directamente del servidor de origen.

Con respecto a la idea anterior, primero hay que entender cómo viaja el contenido en CloudFront. Hay tres niveles:

Servidor de origen → Caché de borde regional → Ubicación de borde → Usuario

* **Servidor de origen:** donde está el contenido original (por ejemplo, un bucket de S3 o tu servidor web).

* **Caché de borde regional:** un punto intermedio, más grande, entre las ubicaciones de borde y el origen.

* **Ubicación de borde (*edge location*):** un punto pequeño, muy cerca del usuario, que guarda copias (caché) del contenido más solicitado.

### El problema que resuelve

Las ubicaciones de borde tienen un espacio limitado, así que solo guardan lo que se pide con frecuencia. El contenido poco popular se elimina de ellas después de un tiempo.

Sin la caché regional, cuando alguien pidiera ese contenido poco popular, CloudFront tendría que ir hasta el servidor de origen, que está lejos y responde más lento.

## Características de la infraestructura de AWS
Consideremos, entonces, los beneficios que ofrece esta infraestructura:

* Elasticidad y escalabilidad:
    * Infraestructura elástica: adaptación dinámica de la capacidad.
    * Infraestructura escalable: se adapta para admitir el crecimiento.

* Tolerancia a errores:
    * Funcionamiento correcto en presencia de un error.
    * Redundancia integrada de los componentes.

* Alta disponibilidad:
    * Alto nivel de rendimiento operativo.
    * Tiempo de inactividad minimizado.
    * Sin intervención humana.

![alt text](imagenes/image-4.png)