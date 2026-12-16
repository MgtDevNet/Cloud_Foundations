# Organizaciones de AWS 
En función del tamaño de su negocio, a veces es más sencillo asignar cuentas de AWS distintas a cada departamento o equipo. Esto permitirá que cada grupo disponga de un informe claro y definido sobre su uso y sus gastos, cuando ese es el caso, se necesita un servicio que vincule todas esas cuentas independientes. AWS organizations se usa para la facturación unificada de varias cuentas. 

**AWS Organizations** se trata de un servicio gratuito de administración de cuentas que le permite unificar varias cuentas de AWS en un árbol organizativo en el cual cada ramificación representa un departamento o un equipo. 

AWS organizations incluye funciones de facturación unificada y de administración de la seguridad de la organización. 

## Terminología de AWS organizations
![alt text](../imagenes/image4.png)

El diagrama muestra una organización básica o nodo de raíz que consta de siete cuentas organizadas en cuatro unidades organizacionales u OU(organizative unite). La unidad organizativa es una ramificación de cuentas que incluso puede contener otras ramificaciones. Esta jerarquía es como un árbol al revés, con la raíz en la parte superior. 

* Una ramificación solo puede tener un elemento principal y cada cuenta puede ser miembro de solo una ramificación. 

* Una cuenta es la cuenta estándar de AWS que contiene sus recursos de AWS 

## Características y beneficios clave.
En general, AWS Organizations le permite hacer algo más que solo unificar cuentas para facturación. También puede utilizarlo para aplicar: 

* **Controles de seguridad a una o más de las cuentas representadas**:
    * Controle el acceso con AWS Identity and Acces Managment (IAM)

    * Las políticas de IAM le permiten otorgar o denegar el acceso a los servicios de AWS a usuarios, grupos y funciones.

    * Las políticas de control de servicios (SCP) le permiten otorgar o denegar el acceso a los servicios de AWS a cuentas individuales o grupales en una unidad organizativa (OU) 

AWS Organizations no reemplaza la asociación de políticas de AWS Identity and Access Management (AWS IAM)con usuarios, grupos y roles en una cuenta de AWS.

Con las políticas de IAM, puede permitir o denegar el acceso a servicios de AWS (como Amazon S3), recursos individuales de AWS (como un bucket de S3 específico) o acciones individuales de API (como s3:CreateBucket). 

Una política de IAM solo puede aplicarse a usuarios, grupos o roles de IAM y no podrá restringir al usuario de la cuenta raíz de AWS.

En cambio, con Organizations, se pueden utilizar políticas de control de servicios (SCP)para permitir o denegar el acceso a servicios de AWS específicos a cuentas de AWS individuales o a grupos de cuentas en una OU. Las acciones especificadas de una SCP asociada afectan a todos los usuarios, grupos y roles de IAM de una cuenta, incluso al usuario de la cuenta raíz de AWS.

* **Configuración de organizaciones**
    * Paso 1: Crear una organización con la cuenta de AWS actual como la cuenta principal y luego invitar a una cuenta de AWS a que se una a su organización y crear otra cuenta como cuenta de miembro.

    * Paso 2: Crear 2 unidades organizativas en la nueva organización y colocar las cuentas miembro en esas OU.

    * Paso 3: Crear políticas de control de servicios que permita aplicar restricciones a las acciones que se puedan delegar en los usuarios y roles de las cuentas miembro.

    * Paso 4: Realizar la prueba de restricciones. Inice sesión como usuario en cada uno de los roles, como OU uno y OU dos y vea cómo las políticas de control de servicios afectan el aceso a las cuentas. 

    También puede usar el simulador de políticas de IAM para realizar pruebas y solucionar problemas de las políticas basadas en IAM y en recursos que estén asociadas a los usuarios, los grupos, o los roles de IAM en su cuenta de AWS. 

## Acceso a AWS Organizations
Al igual que otros servicios, AWS Organizations se puede administrar a traves de diferentes interfaces:

* La consola de administración de AWS en una interfaz basada en navegador que se puede usar para administrar la organización y recursos de AWS. 

* Las herramientas de la interfaz de línea de comandos de AWS (CLI) le permiten ingresar comandos para relizar tareas de AWS Organizations. Lo cua puede ser más rápido y práctico que usar la consola.

* Kits de desarrollo de software (SDK) para realizar tareas como firmar solicitudes de manera criptográfica, administrar errores y volver a intentar solicitudes de forma automática. Están compuestos por bibliiotecas y código de muestra para distintos lenguajes y plataformas de programación. 

* La API de consultas HTTPS de AWS Organizations otorga acceso mediante programación a AWS Organizations. Puede usar la API para genrar solicitudes HTTPS directamente al serivicio incluyendo un código para firmar digitalemnte las solicitudes  con sus credenciales. 

Resúmen: AWS Organizations es un servicio que permite administrar de forma centralizada varias cuentas de AWS. Se organiza como un árbol: la cuenta de administración crea la organización, cuyo nodo superior es la raíz. De ella se crean unidades organizativas (OU) que agrupan cuentas miembro. Con las políticas de control de servicios (SCP) se limitan los servicios y acciones máximos disponibles en cada OU o cuenta. Además, ofrece facturación consolidada: una sola factura para todas las cuentas, con posibles descuentos por volumen.

Ojo, hay limitaciones en la cantidad de unidades organizacionales y en todo lo que se puede crear o controlar. 