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
La autenticación es un concepto básico de segurida informática. Un usuario o un sistema debe, en primer lugar, demostrar su identidad presentando algún tipo de identificación para demostrar quién es antes de poder entrar a un área restringida, esto aplica para conceder acceso a los servicios de AWS. Cuando define un usuario de Identity and Acces Managment, selecciona qué tipo de acceso se le permitirá. Puede asignar dos tipos diferentes de acceso a los usuarios como sigue: 

1. Acceso mediante programación:
- Se autentica con lo siguiente: 
    - ID de clave de acceso. 
    - Clave de acceso secreta. 

-Proporciona acceso a la **CLI de AWS** y al **SDK de AWS**. 

2. Acceso a la consola de administraicón de AWS. 
- Se autentica con lo siguiente: 
    - ID de cuenta o alias de 12 dígitos. 
    - Nombre de usuario de IAM. 
    - Contraseña de IAM. 
- Se está habilitada, Multi-Factor Autethentication (MFA) solicita un código de autenticación.  

**MFA DE IAM**
Para aumentar la seguridad de los servicios, se recomienda habilitar la MFA que significa Multi-Factor Authentication y es una forma de agregar información adicional para que se conceda acceso a un usuario, es decir, además de agregar el nombre de usuario y contraseña, MFA requiere un código de autenticación único para acceder a los servicios de AWS.La idea es protegerse en caso de que se ponga en reisgo una contraseña, incluso si alguien conoce el ID y la contraseña del usuario. Esto hace que sea mucho más difícil violar la seguridad de una cuenta. 

Las opciones para generar el token de autenticación MFA incluyen aplicaiones virtuales compatibles con MFA, como Google Authenticator, dispositivos MFA físcos, como los de Gemalto.

## Autorización: qué acciones están permitidas. 
La autorización es el proceso en el que se determina qué permisos se deben conceder a un usuario o servicio. Una vez que se ha autenticado un usuario, para obtener acceso a cualquier servicio, debe ser autorizado. 

![alt text](image-4.png)


De forma predeterminada, los usuarios de Identity and Access managment. Por lo tanto, debe conceder los permisos de forma explícita creando una política y asociándola al usuario según corresponda. La idea de que los grupos de usuario y los roles no tengan acceso cuando se crean está relacionado con el **principio del mínimo privilegio** que consiste en otorgar la mínica cantidad de permisos que se necesiten para realizar un tarea determada. Este concepto de mínimo privilegio es un concepto importante para la seguridad informática el cual promueve que conceda a los usuarios únicamente los privilegios mínimos que estos necesiten. Seguir este consejo de seguridad sobre conceder el mínimo privilegio es una práctica recomendada. 

Los permisos determinan qué recursos y operaciones están permitidas: 

- De forma predeterminada, todos los permisos están denegados implícitamente, es decir, la mayoría de recursos están cerrados en el momento de creación y usted concede el acceso a ellos o asocia políticas a los usuarios, los grupos o los roles.

- Si algo está denegado explícitamente, nunca de permite. 

- Determine las tareas que tienen que realizar los usuarios y elabora políticas para permitirles completar SOLO dichas tareas . 

## Políticas de IAM
Una política de Identity and Access managment, es un documento escrito con notación de objetos JavaScript (JSON) que enumera los permisos que habilitan o deniegan el acceso a los servicios en AWS. 

Existen dos tipos de políticas de IAM: basadas en identidad y basadas en recursos. 