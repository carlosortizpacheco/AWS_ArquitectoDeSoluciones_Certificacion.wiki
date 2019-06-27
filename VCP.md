Amazon Virtual Private Cloud (Amazon VCP) te permite aprovisionar una sección aislada de forma lógica de la Cloud de AWS donde podrá lanzar recursos de AWS en una red virtual que defina. Puede controlar todos los aspectos del entorno de red virtual, incluida la selección de su propio rango de direcciones de IP, la creación de subredes y la configuración de tablas de enrutamiento y puertas de enlace de red.

## Que puedo hacer en una VCP?
Crear instancias dentro de una subred que eligas.
Asignar rangos personalizados de IP en cada subred.
Configurar tablas de ruteo entre subredes.
Crear puertas de enlace y asignarlas a las subredes (o no).
Mejor control a nivel seguridad sobre tus recursos de AWS.
Grupos de seguridad para las instancias.
Listas de control de acceso de red.

## Default VPC vs Custom VPC
Default VPC es creada por defecto, permitiéndote lanzar instancias inmediatamente.
Todas las subredes en la VPC por defecto tienen una puerta de enlace asociada.
Cada instancia EC2 tiene una dirección IP publica y privada.
Si borras la VPC por defecto, la única manera de recuperarla es contactando AWS.

## Asociación de VPCs
Permite conectar una VPC con otra mediante una ruta de red directa usando direcciones IP Privadas.
Las instancias se conectan entre ellas como si estuvieran en la misma red privada virtual.
Puedes asociar VPC's con otras cuentas AWS tambien, o dentro de la misma cuenta.
Asociacion de VPC's se comporta como un hub, una VPC central se conecta con otras 4 por ejemplo. 