# Sección 6: Trabajo para garantizar la conformidad

## Programas de conformidad de AWS
- Los clientes están sujetos a diferentes reglamentos y requisitos de seguridad y conformidad.

- AWS colabora con organismos de certificación y auditores independientes para ofrecer a los clientes información detallada sobre las políticas, los procesos y los controles que establece y aplica AWS.

La conformidad especifica los requisitos para establecer, implementar, mantener y mejorar continuamente un sistema de administración de seguridad de la información. Para la certificación se requieren un desarrollo y una implementación rigurosos de la seguridad.

El sistema de administración de seguridad de la información define la forma en que AWS administra integralmente la seguridad. Además, AWS ofrece características de seguridad y acuerdos legales diseñados para ayudar a los clientes a cumplir las regulaciones y las leyes comunes.

![alt text](image-16.png)

## AWS Config
AWS Config es un servicio con el que puede analizar, auditar y evaluar la configuración de sus recursos de AWS. Este servicio mantiene un historial de su configuración de AWS y le permite definir quién puede cambiar qué y dónde. Lo anterior se logra monitoreando y registrando continuamente la configuración de sus recursos de AWS. Además, permite automatizar la evaluación de las configuraciones registradas con respecto a un conjunto de reglas.

También puede revisar los cambios en la configuración y las relaciones entre los recursos de AWS. Puede revisar los historiales detallados de la configuración y determinar la conformidad general con respecto a las configuraciones especificadas en sus directrices internas. Esta comparación le permite simplificar la conformidad, las auditorías, los análisis de seguridad, la administración de cambios y la resolución de problemas operativos.

AWS Config es un servicio regional; para realizar el seguimiento de los recursos entre regiones, debe habilitarlo en todas las regiones que desee utilizar.

AWS Config ofrece una característica de agregador, que puede mostrar recursos en varias regiones e incluso en varias cuentas.

## AWS Artifact
AWS Artifact es un servicio que proporciona descargas bajo demanda de documentos de seguridad y conformidad de AWS.

- Puede enviar los documentos de seguridad y conformidad a sus auditores para demostrar la seguridad y la conformidad de su infraestructura y sus servicios de AWS.

- Puede usar estos documentos como directrices para evaluar su propia arquitectura en la nube y la efectividad de los controles internos de su empresa.

- AWS Artifact solo proporciona documentos sobre AWS; los clientes de AWS son los responsables de desarrollar u obtener documentos que demuestren la seguridad y la conformidad de sus aplicaciones.

- Se puede usar para revisar, aceptar y realizar un seguimiento del estado de los acuerdos con AWS, como el acuerdo para socio empresarial (BAA).

Con AWS Artifact puede aceptar los acuerdos con AWS y designar las cuentas de AWS que pueden procesar legalmente información restringida. Para aceptar un acuerdo en nombre de varias cuentas, cree una organización con AWS Organizations.