# Sección 2: AWS Identity and Access Management (IAM)

Identity and Access Management es uno de los primeros servicios que utilizará en AWS. Es el servicio que le permite definir los usuarios y los tipos de acceso que se les concederán. Se trata de un servicio gratuito: no se cobra por definir usuarios, grupos, roles ni controles de acceso. Además, es un servicio global; es decir, los recursos de IAM están disponibles en todas las regiones de la nube de AWS.

IAM permite controlar el acceso a todos sus servicios de AWS mediante políticas que se asignan a usuarios específicos para definir grupos operativos como administradores de sistemas, administradores de bases de datos, administradores de almacenamiento y administradores de seguridad. También gestiona la autenticación y la verificación de acceso de un usuario, de un rol o el acceso a un recurso específico.

En resumen, IAM es una herramienta que administra de forma centralizada el acceso para lanzar, configurar, administrar y terminar los recursos en su cuenta de AWS. Proporciona un control preciso sobre el acceso a los recursos, incluida la administración de quién puede acceder a ellos, cómo puede hacerlo y a qué recursos puede obtener acceso. Asimismo, usted puede conceder diferentes permisos a distintas personas o incluso a aplicaciones.

## IAM: componentes esenciales
IAM permite definir los siguientes elementos:

![alt text](image-3.png)

1. Un **usuario** suele ser una persona a la que se le ha permitido acceder a la cuenta de AWS. Debe tener un nombre único, sin espacios, y usted debe asignarle una forma de identificación.

2. Un **grupo** es un mecanismo de eficiencia para aplicar permisos. Básicamente, usted define un grupo y le aplica una política de acceso. Luego, puede agregar o eliminar usuarios sin necesidad de asociar políticas directamente a cada uno de ellos. Los grupos son útiles para definir cuidadosamente el acceso de equipos con diferentes responsabilidades, como administradores de bases de datos, desarrolladores y auditores.

3. Una **política** es un documento que define el acceso a uno o más servicios. Las políticas se crean de forma independiente de los usuarios y los grupos. Además, se pueden asociar para habilitar los controles de acceso que definen.

4. Un **rol** es un mecanismo para conceder acceso temporal a los servicios de AWS. Por ejemplo, un usuario puede asumir un rol para acceder a un servicio que normalmente no tiene disponible. El usuario asume el rol, se ocupa del servicio según sea necesario y, luego, vuelve a su acceso habitual. Esto es similar al comando `sudo` en los sistemas operativos Linux, con el que un usuario puede realizar una función administrativa que no suele estar disponible para él. Un rol es una forma de conceder acceso a los recursos de forma temporal y solo a determinadas aplicaciones o usuarios.

## Autenticarse como usuario de IAM para obtener acceso
La autenticación es un concepto básico de seguridad informática. Un usuario o un sistema debe, en primer lugar, demostrar su identidad presentando algún tipo de identificación antes de poder entrar a un área restringida. Esto también aplica para conceder acceso a los servicios de AWS. Cuando define un usuario de Identity and Access Management, selecciona qué tipo de acceso se le permitirá. Puede asignar a los usuarios dos tipos diferentes de acceso:

1. **Acceso mediante programación:**
    - Se autentica con lo siguiente:
        - ID de clave de acceso.
        - Clave de acceso secreta.
    - Proporciona acceso a la **CLI de AWS** y al **SDK de AWS**.

2. **Acceso a la consola de administración de AWS:**
    - Se autentica con lo siguiente:
        - ID de cuenta de 12 dígitos o alias.
        - Nombre de usuario de IAM.
        - Contraseña de IAM.
    - Si está habilitada, la Multi-Factor Authentication (MFA) solicita un código de autenticación.

### MFA de IAM

Para aumentar la seguridad de los servicios, se recomienda habilitar la MFA (*Multi-Factor Authentication*). La MFA es una forma de solicitar información adicional para conceder acceso a un usuario; es decir, además del nombre de usuario y la contraseña, requiere un código de autenticación único para acceder a los servicios de AWS. La idea es protegerse en caso de que se ponga en riesgo una contraseña, incluso si alguien conoce el ID y la contraseña del usuario. Esto hace que sea mucho más difícil violar la seguridad de una cuenta.

Las opciones para generar el token de autenticación MFA incluyen aplicaciones virtuales compatibles con MFA (como Google Authenticator) y dispositivos MFA físicos (como los de Gemalto).

## Autorización: qué acciones están permitidas
La autorización es el proceso en el que se determina qué permisos se deben conceder a un usuario o servicio. Una vez que un usuario se ha autenticado, debe ser autorizado para obtener acceso a cualquier servicio.

![alt text](image-4.png)

De forma predeterminada, los usuarios de Identity and Access Management no tienen permisos. Por lo tanto, debe conceder los permisos de forma explícita creando una política y asociándola al usuario según corresponda. La idea de que los grupos de usuarios y los roles no tengan acceso cuando se crean está relacionada con el **principio del mínimo privilegio**, que consiste en otorgar la mínima cantidad de permisos que se necesiten para realizar una tarea determinada. El mínimo privilegio es un concepto importante de la seguridad informática, que promueve conceder a los usuarios únicamente los privilegios que necesiten. Seguir este principio es una práctica recomendada.

Los permisos determinan qué recursos y operaciones están permitidos:

- De forma predeterminada, todos los permisos están denegados implícitamente; es decir, la mayoría de los recursos están cerrados en el momento de su creación, y usted concede el acceso a ellos o asocia políticas a los usuarios, los grupos o los roles.

- Si algo está denegado explícitamente, nunca se permite.

- Determine las tareas que tienen que realizar los usuarios y elabore políticas que les permitan completar **solo** dichas tareas.

## Políticas de IAM
Una política de Identity and Access Management es un documento escrito con notación de objetos de JavaScript (JSON) que enumera los permisos que habilitan o deniegan el acceso a los servicios de AWS.

Existen dos tipos de políticas de IAM: basadas en identidad y basadas en recursos.

### Políticas basadas en identidad
- Estas políticas se asocian a cualquier entidad de IAM:
    - Un usuario de IAM, un grupo de IAM o un rol de IAM.

- Las políticas especifican lo siguiente:
    - Acciones que puede realizar la entidad.
    - Acciones que la entidad no puede realizar.

- Una sola política se puede asociar a varias entidades.
- Una sola entidad puede tener varias políticas asociadas.

### Políticas basadas en recursos
- Están asociadas a un recurso (como un bucket de S3).

----------------------------
Veamos un ejemplo de política de IAM.

![alt text](image-5.png)

Toda acción que no esté explícitamente permitida estará denegada, y toda acción que esté explícitamente denegada lo estará siempre. Es decir, **el acceso instantáneo no existe hasta que lo permita de manera explícita con una política**. Sin embargo, si una política deniega explícitamente un acceso, no importa si este se permite en otro lugar.

Si existe una contradicción entre una declaración de permiso y una de denegación, la declaración de denegación siempre gana.

En el ejemplo se permite el acceso a la tabla de DynamoDB cuyo nombre está representado por `table-name` y al bucket de S3 cuyo nombre está representado por `bucket-name`, así como a todos los objetos que contiene. La política también incluye un elemento explícito llamado **NotResource**, que ayuda a garantizar que los usuarios no puedan usar ningún otro recurso de DynamoDB o S3. Aunque se hayan concedido permisos en otra política, el acceso se denegará.

### Comparación de los dos tipos de políticas
![alt text](image-6.png)

Mientras que las políticas basadas en identidad se asocian a un usuario, grupo o rol, las políticas basadas en recursos se asocian a un recurso, como un bucket de S3. Estas políticas para buckets especifican quién puede obtener acceso al recurso y qué acciones puede realizar en él. Además, estas políticas solo pueden ser insertadas y no pueden administrarse. Por último, solo se admiten en algunos servicios de AWS.


## Permisos de IAM
![alt text](image-7.png)

Las políticas de IAM permiten ajustar en detalle los privilegios que se conceden a usuarios, grupos y roles de IAM, además de a algunos recursos. Cuando IAM determina si se concede un permiso, primero comprueba la existencia de políticas de denegación explícita. Si no existe ninguna denegación explícita, comprueba si existen políticas de permiso explícito. Si no existen declaraciones explícitas de permiso ni de denegación, IAM vuelve al valor predeterminado, que es denegar el acceso. Esto es lo que llamamos denegación implícita, pues el usuario solo podrá realizar la acción si esta se permite explícitamente y no existen declaraciones de denegación en ningún otro lugar.

## Grupos de IAM
![alt text](image-8.png)

Un grupo de IAM es un conjunto de usuarios de IAM. Un grupo se usa para conceder los mismos permisos a varios usuarios; los permisos se conceden cuando se asocian una o varias políticas de IAM al grupo. Un usuario puede pertenecer a varios grupos. No hay grupos predeterminados. Los grupos no pueden estar anidados.


## Roles de IAM
Un rol de IAM es una identidad de IAM que se puede crear en la cuenta y que tiene permisos específicos. Es similar a un usuario de IAM, ya que también es una identidad de AWS a la que se asocian políticas de permisos, y estos permisos determinan lo que la identidad puede hacer y lo que no en AWS. Sin embargo, en vez de asociarse a una sola persona, el rol se crea para que pueda asignarse a cualquiera que lo necesite. Además, un rol no tiene asociadas credenciales estándar de largo plazo, como una contraseña o claves de acceso. En su lugar, cuando se asume un rol, este proporciona credenciales de seguridad temporales para la sesión en ese rol.

### Ejemplo de uso de un rol de IAM
![alt text](image-9.png)


### Aclaraciones

```
Cuenta de AWS (la tuya)
 ├── Usuario raíz (root): tu correo y contraseña de registro
 ├── Usuarios de IAM: Ana, Carlos, Luisa…
 ├── Grupos de IAM: Desarrolladores (Ana, Carlos), Auditores (Luisa)
 ├── Roles de IAM: RolEC2LeerS3…
 └── Recursos: instancias EC2, buckets de S3, bases de datos…
```

**Cada elemento:**

- **Cuenta de AWS:** es el contenedor de todo (tus recursos, tu facturación y tus identidades). Es la que creaste gratis y tiene un ID de 12 dígitos.
- **Usuario raíz (root):** la identidad con la que creaste la cuenta (tu correo). Tiene acceso total e ilimitado y no se puede restringir con políticas de IAM. AWS recomienda no usarlo para el trabajo diario y protegerlo con MFA.
- **Usuario de IAM:** una identidad dentro de tu cuenta, para una persona o una aplicación. Nace sin permisos (mínimo privilegio) y tú le das solo los que necesita. Inicia sesión con el ID de la cuenta, su nombre de usuario y su contraseña.
- **Grupo de IAM:** un conjunto de usuarios de IAM de la misma cuenta, para asignarles permisos a todos a la vez. Un usuario puede estar en varios grupos, pero los grupos no se anidan.
- **Rol de IAM:** una identidad con permisos que no pertenece a nadie en particular. Lo asume temporalmente un usuario, una aplicación o un servicio (como EC2), y entrega credenciales temporales, no una contraseña fija.

Una identidad es "quién eres" para AWS: algo que se puede autenticar (es decir, que puede demostrar quién es) y que tiene permisos asociados. En IAM hay tres tipos: el usuario raíz, los usuarios de IAM y los roles. Los grupos no son identidades en sí; solo reúnen usuarios para darles permisos.

#### Analogía: un edificio de oficinas con tarjetas de acceso

| AWS | Edificio |
|---|---|
| **Cuenta de AWS** | El **edificio** de tu empresa |
| **Usuario raíz** | El **dueño** del edificio, con la **llave maestra** que abre todo. No la usa a diario; la guarda en una caja fuerte |
| **Usuario de IAM** | Un **empleado** con su **carné personal** (con nombre y foto). Al entrar no puede abrir ninguna puerta hasta que le activan los accesos |
| **Política** | La **lista de puertas** que abre un carné |
| **Grupo de IAM** | Un **departamento**: todo el personal de Contabilidad puede abrir la oficina de archivos. Si llega un contador nuevo, lo metes en el departamento y hereda los accesos |
| **Rol de IAM** | Un **carné de visitante o de turno**, que no tiene nombre. Quien lo toma obtiene sus accesos **mientras lo lleva puesto** y luego lo devuelve |
| **MFA** | Además del carné, la puerta pide tu **huella** |


![alt text](image-19.png)