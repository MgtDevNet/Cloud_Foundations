# Sección 2: AWS Identity and Access Management (IAM)

Identity and Access Management es uno de los primeros servicios que utilizará en AWS. Es el servicio que le permite definir los usuarios y los tipos de acceso que se les concederán. Se trata de un servicio gratuito: no se cobra por definir usuarios, grupos, roles ni controles de acceso. Además, es un servicio global; es decir, los recursos de IAM están disponibles en todas las regiones de la nube de AWS.

IAM permite controlar el acceso a todos sus servicios de AWS mediante políticas que se asignan a usuarios específicos para definir grupos operativos como administradores de sistemas, administradores de bases de datos, administradores de almacenamiento y administradores de seguridad. También gestiona la autenticación y la verificación de acceso de un usuario, de un rol o el acceso a un recurso específico.

En resumen, IAM es una herramienta que administra de forma centralizada el acceso para lanzar, configurar, administrar y terminar los recursos en su cuenta de AWS. Proporciona un control preciso sobre el acceso a los recursos, incluida la administración de quién puede acceder a ellos, cómo puede hacerlo y a qué recursos puede obtener acceso. Asimismo, usted puede conceder diferentes permisos a distintas personas o incluso a aplicaciones.

## IAM: Componentes escenciales
IAM permite definir algunos elementos que así lo requieren:   

![alt text](image-3.png)

1. Un usuario suele ser una persona a la que se le ha permitido acceder a cuenta de AWS. Debe tener un nombre único sin espacios y debe asignarle una forma de identificación. 

2. Un grupo es un mecanismo de eficiencia para aplicar permisos. Básicamente, debe definir un grupo y aplicarle una política de acceso. Luego, puede agregar o eliminar usuarios sin necesidad de asociar políticas directamente a cada uno de ellos. Los grupos son útiles para definir cuidadosamente el acceso de equipos con diferentes responsabilidades como administradores de bases de datos, desarrolladores y auditores.

3. Una política es un documento que define el acceso a uno o más servicios. Las políticas se crean de forma independiente de los usuarios y los grupos. Además, se pueden asociar para habilitar los controles de acceso que definen. 

4. Un rol es un mecanismo para conceder acceso temporal a los servicios de AWS. Por ejemplo, un usuario puede asumir un rol para acceder a un servicio que no está disponible normalmente. El usuario asume el rol, se ocupa del servicio según sea necesario y, luego, vuelve a su acceso habitual. Esto es similar al comando `sudo` en los sistemas operativos Linux, con que el que un usuario puede realizar una función administrativa que no suele estar disponible para él. Un rol es una forma de conceder acceso a los recursos de forma temporal y solo a determinadas aplicaciones o usuarios. 

## Autenticarse como usuario de IAM para obtener acceso 