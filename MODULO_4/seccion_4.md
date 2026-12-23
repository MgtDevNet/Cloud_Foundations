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

- Las políticas de control ser servicios son similares a las políticas de permisos de IAM y usan prácticamente la misma sintaxis; sin embargo, las políticas de control de servicios nunca conceden permisos. Estas son políticas de sintaxis JSON que especifican los permisos máximos para una organizacíon o unidad organizativa. Asociar una política de control de servicios a la raíz de una organización a una OU establede una protección para las acciones que pueden realizar las cuentas de la raíz de la organización o OU; sin embargo, no representa un sustituto para las configuraciones bien administradas de cada una. Además, tend´ra que asociar políticas de IAM a los usuarios y a los roles de las cuentas de su organización para concederles realmente los permisos 