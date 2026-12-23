# Sección 3: Protección de una cuenta nueva de AWS 
## Acceso de usuario raíz de la cuenta de AWS frente al acceso de IAM. 
![alt text](image-10.png)

Cuando se crea una cuenta de AWS por primera vez, comienza con una identidad única que tiene acceso total a todos los servicios de AWS que es la que conocemos como la cuenta raíz de AWS (root) y se accede a ella iniciando sesión en la consola de administración de AWS con la dirección email y la contraeña usada para la creación de la cuenta. 

La cuenta raíz de AWs tiene acceso completo a TODOS los recursos de la cuenta; sin embargo, AWS recomienda encarecidamente que no se use esta cuenta raíz para las interacciones cotidianas, en su lugar, recomienda usar IAM para crear usuarios ligados a esta cuenta raíz con permisos especiales y seguir el principio de mínimo privilegio. **Se recomienda nada más que usar la cuenta raíz solo cuando sea necesario**. 

ejemplos de acciones que solo se pueden realizar con el usuario raíz de la cuenta: 

- Actualizar contraseña del usuario raíz de la cuenta. 
- Restaurar permisos de un usuario de IAM. 
- Cambiar el plan de AWS support. 
- Cambiar la configuración de la cuenta

### Paso 1. Deje de usar el usuario raíz de la cuenta tan pronto como sea posible
![alt text](image-11.png)

No nos podemos olvidar de copiar el enlace de inicio de sesión de la página el panel de la consola del IAM y cierre la sesión de usuario raíz, por último, acceda al enlace de inicio de sesión que ha copiado e inicie sesión con sus nuevas credenciales de usuario sin olvidar guardar las credenciales de usuario raíz de su cuenta y el dipositivo MFA en un lugar seguro. 

### Paso 2. Habilite Multi-Factor Authentication (MFA)

![alt text](image-12.png)

### Paso 3. AWS CloudTrail

![alt text](image-13.png)

Recordemos que AWS CloudTrail es un servicio que registra todas las solicitudes  de API a los recursos de su cuenta. De esta forma, permite realizar auditorías operativas en su cuenta. Este es el servicio de inicio de sesión de referencia que define el quién, el qué, el cuándo y el dónde de sus interacciones de la API. 

Los registros de CloudTrail son la base de las investigaciones forenses y de seguridad. También son útiles para documentar la conformidad cuando es necesario. 

CloudTrail está habilitado de forma predetermianda cuando crea su cuenta y mantiene un registro de actividad de los eventos de admin de cuenta de los últimos 90 días y se puede extender a más días en caso de ser necesario. 

### Paso 4. Habilite un informe de facturación, como el informe de uso y costo de AWS. 
![alt text](image-14.png)



#### Laboratorio
- Lo que el lab quiere que entiendas
- Los usuarios nacen sin permisos (mínimo privilegio).
- Los permisos se asignan a grupos y los usuarios los heredan.
- Lo que no está permitido explícitamente, está denegado.
- Hay políticas administradas (reutilizables) e insertadas (de una sola identidad).
- El usuario de IAM entra con la URL de la cuenta + usuario + contraseña, exactamente lo que vimos en teoría.


forma del json de una política
Choose the plus (+) icon next to the AmazonEC2ReadOnlyAccess policy to view the policy details.

Note: A policy defines what actions are allowed or denied for specific AWS resources. 

This policy is granting permission to List and Describe information about EC2, Elastic Load Balancing, CloudWatch and Auto Scaling. This ability to view resources, but not modify them, is ideal for assigning to a Support role.

The basic structure of the statements in an IAM Policy is:

Effect says whether to Allow or Deny the permissions.

Action specifies the API calls that can be made against an AWS Service (eg cloudwatch:ListMetrics).

Resource defines the scope of entities covered by the policy rule (eg a specific Amazon S3 bucket or Amazon EC2 instance, or * which means any resource).

{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:Get*",
                "s3:List*",
                "s3:Describe*",
                "s3-object-lambda:Get*",
                "s3-object-lambda:List*"
            ],
            "Resource": "*"
        }
    ]
}