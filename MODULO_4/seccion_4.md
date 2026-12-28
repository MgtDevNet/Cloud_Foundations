# Sección 4: Protección de cuentas. 
A continuación veremos cómo proteger varias cuentas con el servicio de AWS Organizations. 

## AWS Organizations. 
- Este es un servicio que permite consolidar varias cuenta de AWS para que se puedan administrar de forma centralizada. 

- Caractarísticas de seguridad de AWS organizations: 
    - Agrupa las cuentas de AWS en unidades organizativas (OU) y  asocian las diferentes políticas de acceso a cada una de ellas.

    - Permite integración y compatibilidad con IAM: Los permisos para un usuario son la intersección de lo que AWS Organizations permite y lo que IAM concede en esa cuenta.

    - Utiliza políticas de control de servicios para establecer el control sobre las acciones de API y lo servicios de AWS a los que cada cuenta de AWS puede obtener acceso. 

Por ejemplo, si tiene cuenta que solo deber tener permiso para acceder a determinados servicios de AWS, puede colocar esas cuentas en una OU, luego, puede definir una política que bloquee el acceso de OU a los servicios que no cumplen esos requisitos. 

De la misma forma que Identity and ACcess Managment gestiona grupos y políticas para los usuarios, AWS Organizations gestiona grupos y políticas para varias cuentas de AWS. Esto le permitirá tener una cuenta independiente para cada departamento o equipo y seguir representando su negocio como una única unidad lógica. 

Otra característica de seguridad es que AWs organizations es compatible con Identity and Acces Managment. Con AWS organizations, se amplía ese control al nivel de cuenta, si es necesario, ya que le permite controlar lo que puede hacer los usuarios y los roles de una cuenta, de una fomra similar a como lo hace IAM. Este control está por encima del que puede tener con un grupo de cuentas independientes. 

## AWS Organizations: política de control de servicios
- Las políticas de control de servicios (SCP) ofrecen control centralizado sobre las cuentas. 
    - Limita los permisos disponibles en una cuenta que forma parte de la organización. 

- Garantiza que las cuentas cumplan con las directrices de control de acceso. 

- Las SCP son similares a las políticas de permisos de IAM: 
    - Usan una sintaxis similar. 
    - Sin embargo, Una SCP nunca concede permisos. 
    - En su lugar, las SCP especifican los permisos máximos para una organización.  

- Las políticas de control de servicios no están disponibles si su organización ha habilitado únicamente la característica de facturación consolidada. 

- Las políticas de control ser servicios son similares a las políticas de permisos de IAM y usan prácticamente la misma sintaxis; sin embargo, las políticas de control de servicios nunca conceden permisos. Estas son políticas de sintaxis JSON que especifican los permisos máximos para una organizacíon o unidad organizativa. Asociar una política de control de servicios a la raíz de una organización a una OU establede una protección para las acciones que pueden realizar las cuentas de la raíz de la organización o OU; sin embargo, no representa un sustituto para las configuraciones bien administradas de cada una. Además, tendrá que asociar políticas de IAM a los usuarios y a los roles de las cuentas de su organización para concederles realmente los permisos. 

### AWS Organizations y unidades organizativas

Mientras que IAM administra lo que ocurre **dentro** de una cuenta de AWS (usuarios, grupos, roles y políticas), **AWS Organizations** administra **varias cuentas de AWS a la vez** desde un nivel superior, algo necesario porque las empresas suelen tener muchas cuentas (por ejemplo, para desarrollo, pruebas y producción). Organizations crea una estructura en forma de árbol: la **cuenta de administración** crea la organización y la controla, el nodo superior se llama **raíz**, y de ella cuelgan las **unidades organizativas (OU)**, que son agrupaciones de cuentas de AWS (y se pueden anidar), dentro de las cuales están las **cuentas miembro**, cada una con su propio IAM. Sobre la raíz, una OU o una cuenta se aplican **políticas de control de servicios (SCP)**, que se heredan hacia abajo y **no conceden permisos, sino que fijan el máximo permitido**, de modo que una acción solo se puede realizar si la permiten tanto IAM como la SCP. Además, Organizations ofrece **facturación consolidada**, con una sola factura para todas las cuentas y posibles descuentos por volumen. Aunque una OU se parece a un grupo de IAM porque ambos agrupan elementos para aplicarles reglas en conjunto, son distintos: el grupo de IAM reúne **usuarios** dentro de una cuenta, no se puede anidar y sus políticas **dan** permisos; la OU reúne **cuentas completas** en Organizations, se puede anidar y sus SCP **limitan** los permisos de todo lo que hay dentro de esas cuentas.

## AWS Key Managment Service (AWS KMS)
Es un servicio que permite   Características de AWS key Managment Service (AWS KMS): 
- Permite crear y administrar claves de cifrado. 
- permite controlar el uso del cifrado en los servicios de AWs y en sus aplicaciones. 
- Se integra con AWs CloudTrail para registrar el uso de todas las claves. 
- Usa módulos de seguridad de hardware (HSM) Validados por Federal Information Processing Standars 140-2 para proteger las claves. 

## Amazon Cognito
Ofrece soluciones para controlar el acceso a los recursos de AWS desde su aplicaciones: 
- Puede definir los roles ya asignar usuario a diferentes roles con el fin de que su aplicación únicamente pueda acceder a los elementos autorizados para cada usuario.
- Incorpora control de acceso, inicio de sesión y registro de usuarios a sus aplicaciones web y móviles. 
- Escala a millones de usuarios 
- Amazon Cognito usa estándares comunes de administración de identidades. 
- Admite el inicio de sesión con proveedores  de identdiad social, como Facebook, Google y Amazon; y proveedores de identidades empresariales como Microsoft Active Directory a Través del lenguaje de marcado apra confirmaciones de seguridad (SAML) 2.0. 

## AWS Shield
Es un servicio administrado de protección contra ataques de denegación de servicio distribuidos (intentos de saturar un servidor, sitio web o web con tráfico falso) que protege las aplicaciones que se ejecutan en AWS. 

- Protege las aplicaciones que se ejecutan en AWs. 
- Proporciona detección permanente y mitigaciones directas automáticas que minimizan el tiempo de inactividad y la latencia de las aplicaciones. 
- Se puede habilitar AWS Shield Standard sin costo adicional. AWS Shield Advances es un servicio de pago opcional, pues ofrece protección adicional contra ataques mayores y más sofisticados para las aplicaciones que se ejecutan en instancias de Amazon EC2, balanceadores de carga elásticos, Amazon CloudFront, Amazon Global Accelerator y Amazon Route 53. 

De esta manera, no es necesario contactarse con AWS Support para obtener protección DDoS. 



## Ejemplo de Caso de uso de AWS organizations
**Ejemplo: una tienda en línea pequeña** 🛒

La tienda tiene **2 cuentas de AWS**:
- **Tienda-Pruebas:** donde los programadores experimentan.
- **Tienda-Real:** donde está la página que usan los clientes.

Las separan para que si un programador rompe algo mientras experimenta, **la tienda real no se caiga**.

**Problema:** el dueño tiene que revisar **dos facturas** y quiere **evitar que en Pruebas alguien lance servidores carísimos** por accidente.

**Solución con AWS Organizations:**
1. El dueño crea una organización desde una tercera cuenta, **Tienda-Admin** (la cuenta de administración).
2. Crea dos OU y mete una cuenta en cada una:
```
Raíz
├── OU: Experimentos → cuenta Tienda-Pruebas
└── OU: Producción   → cuenta Tienda-Real
```
3. A la OU **Experimentos** le pone una **SCP**: *"Prohibido lanzar servidores grandes"*.

**Resultado:**
- Aunque un programador tenga permisos de administrador en **Tienda-Pruebas**, **no puede** lanzar un servidor caro: la SCP de la OU se lo impide.
- En **Tienda-Real** sí se pueden usar servidores grandes, porque esa OU no tiene la restricción.
- El dueño recibe **una sola factura** con el gasto de todas las cuentas.

En una frase: **Organizations permite poner reglas a grupos de cuentas y pagarlas todas juntas.**

Entonces, ¿cómo administra el dueño las demás cuentas desde Tienda-Admin? No entra con los usuarios raíz de cada una. Entra a Tienda-Admin y desde ahí asume un rol en Tienda-Pruebas o en Tienda-Real (el que AWS crea automáticamente cuando se crea la cuenta desde Organizations). Es el "disfraz" del que hablamos: le da permisos de administrador en la otra cuenta por un tiempo.

En resumen: una organización = varias cuentas, cada una con su propio usuario raíz, todas controladas desde la cuenta de administración.