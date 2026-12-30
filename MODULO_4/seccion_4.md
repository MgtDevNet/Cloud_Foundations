# Sección 4: Protección de cuentas
A continuación, veremos cómo proteger varias cuentas con el servicio AWS Organizations.

## AWS Organizations
- Este es un servicio que permite consolidar varias cuentas de AWS para que se puedan administrar de forma centralizada.

- Características de seguridad de AWS Organizations:
    - Agrupa las cuentas de AWS en unidades organizativas (OU) y asocia diferentes políticas de acceso a cada una de ellas.

    - Permite la integración y la compatibilidad con IAM: los permisos de un usuario son la intersección de lo que AWS Organizations permite y lo que IAM concede en esa cuenta.

    - Utiliza políticas de control de servicios para establecer el control sobre las acciones de API y los servicios de AWS a los que cada cuenta de AWS puede obtener acceso.

Por ejemplo, si tiene cuentas que solo deben tener permiso para acceder a determinados servicios de AWS, puede colocar esas cuentas en una OU. Luego, puede definir una política que bloquee el acceso de la OU a los servicios que no cumplen esos requisitos.

De la misma forma que Identity and Access Management gestiona grupos y políticas para los usuarios, AWS Organizations gestiona grupos y políticas para varias cuentas de AWS. Esto le permitirá tener una cuenta independiente para cada departamento o equipo y seguir representando su negocio como una única unidad lógica.

Otra característica de seguridad es que AWS Organizations es compatible con Identity and Access Management. Con AWS Organizations se amplía ese control al nivel de cuenta, si es necesario, ya que le permite controlar lo que pueden hacer los usuarios y los roles de una cuenta, de una forma similar a como lo hace IAM. Este control está por encima del que se puede tener con un grupo de cuentas independientes.

## AWS Organizations: políticas de control de servicios
- Las políticas de control de servicios (SCP) ofrecen un control centralizado sobre las cuentas.
    - Limitan los permisos disponibles en una cuenta que forma parte de la organización.

- Garantizan que las cuentas cumplan las directrices de control de acceso.

- Las SCP son similares a las políticas de permisos de IAM:
    - Usan una sintaxis similar.
    - Sin embargo, una SCP nunca concede permisos.
    - En su lugar, las SCP especifican los permisos máximos para una organización.

- Las políticas de control de servicios no están disponibles si su organización ha habilitado únicamente la característica de facturación consolidada.

- Las políticas de control de servicios son similares a las políticas de permisos de IAM y usan prácticamente la misma sintaxis; sin embargo, nunca conceden permisos. Son políticas con sintaxis JSON que especifican los permisos máximos para una organización o una unidad organizativa. Asociar una política de control de servicios a la raíz de una organización o a una OU establece una protección para las acciones que pueden realizar las cuentas de la raíz de la organización o de la OU; sin embargo, no sustituye a unas configuraciones bien administradas en cada cuenta. Además, tendrá que asociar políticas de IAM a los usuarios y a los roles de las cuentas de su organización para concederles realmente los permisos.

### AWS Organizations y unidades organizativas

Mientras que IAM administra lo que ocurre **dentro** de una cuenta de AWS (usuarios, grupos, roles y políticas), **AWS Organizations** administra **varias cuentas de AWS a la vez** desde un nivel superior. Esto es necesario porque las empresas suelen tener muchas cuentas (por ejemplo, para desarrollo, pruebas y producción).

Organizations crea una estructura en forma de árbol: la **cuenta de administración** crea la organización y la controla; el nodo superior se llama **raíz**, y de ella cuelgan las **unidades organizativas (OU)**, que son agrupaciones de cuentas de AWS (y se pueden anidar). Dentro de las OU están las **cuentas miembro**, cada una con su propio IAM. Sobre la raíz, una OU o una cuenta se aplican **políticas de control de servicios (SCP)**, que se heredan hacia abajo y **no conceden permisos, sino que fijan el máximo permitido**, de modo que una acción solo se puede realizar si la permiten tanto IAM como la SCP. Además, Organizations ofrece **facturación consolidada**, con una sola factura para todas las cuentas y posibles descuentos por volumen.

Aunque una OU se parece a un grupo de IAM porque ambos agrupan elementos para aplicarles reglas en conjunto, son distintos: el grupo de IAM reúne **usuarios** dentro de una cuenta, no se puede anidar y sus políticas **dan** permisos; la OU reúne **cuentas completas** en Organizations, se puede anidar y sus SCP **limitan** los permisos de todo lo que hay dentro de esas cuentas.

## AWS Key Management Service (AWS KMS)
Características de AWS Key Management Service (AWS KMS):
- Permite crear y administrar claves de cifrado.
- Permite controlar el uso del cifrado en los servicios de AWS y en sus aplicaciones.
- Se integra con AWS CloudTrail para registrar el uso de todas las claves.
- Usa módulos de seguridad de hardware (HSM) validados por Federal Information Processing Standards 140-2 para proteger las claves.

## Amazon Cognito
Ofrece soluciones para controlar el acceso a los recursos de AWS desde sus aplicaciones:
- Puede definir roles y asignar usuarios a diferentes roles con el fin de que su aplicación únicamente pueda acceder a los elementos autorizados para cada usuario.
- Incorpora control de acceso, inicio de sesión y registro de usuarios a sus aplicaciones web y móviles.
- Escala a millones de usuarios.
- Amazon Cognito usa estándares comunes de administración de identidades.
- Admite el inicio de sesión con proveedores de identidades sociales, como Facebook, Google y Amazon; y con proveedores de identidades empresariales, como Microsoft Active Directory, a través del lenguaje de marcado para confirmaciones de seguridad (SAML) 2.0.

## AWS Shield
Es un servicio administrado de protección contra ataques de denegación de servicio distribuidos (intentos de saturar un servidor, un sitio web o una red con tráfico falso) que protege las aplicaciones que se ejecutan en AWS.

- Protege las aplicaciones que se ejecutan en AWS.
- Proporciona detección permanente y mitigaciones directas automáticas que minimizan el tiempo de inactividad y la latencia de las aplicaciones.
- Se puede habilitar AWS Shield Standard sin costo adicional. AWS Shield Advanced es un servicio de pago opcional que ofrece protección adicional contra ataques mayores y más sofisticados para las aplicaciones que se ejecutan en instancias de Amazon EC2, balanceadores de carga elásticos, Amazon CloudFront, AWS Global Accelerator y Amazon Route 53.

De esta manera, no es necesario contactar a AWS Support para obtener protección DDoS.



## Ejemplo de caso de uso de AWS Organizations
**Ejemplo: una tienda en línea pequeña** 🛒

La tienda tiene **dos cuentas de AWS**:
- **Tienda-Pruebas:** donde los programadores experimentan.
- **Tienda-Real:** donde está la página que usan los clientes.

Las separan para que, si un programador rompe algo mientras experimenta, **la tienda real no se caiga**.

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

Entonces, ¿cómo administra el dueño las demás cuentas desde Tienda-Admin? No entra con los usuarios raíz de cada una. Entra a Tienda-Admin y desde ahí asume un rol en Tienda-Pruebas o en Tienda-Real (el que AWS crea automáticamente al crear la cuenta desde Organizations). Es el "disfraz" del que hablamos: le da permisos de administrador en la otra cuenta por un tiempo.

En resumen: una organización = varias cuentas, cada una con su propio usuario raíz, todas controladas desde la cuenta de administración.