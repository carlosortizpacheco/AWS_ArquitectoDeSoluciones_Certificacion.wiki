DNS es un servicio que convierte nombres de dominio familiares a direcciones IP.
Las computadoras utilizan las direcciones IP para identificarse entre ellas en una red. Comúnmente se utilizan dos formatos: IPv4 e IPv6.

## IPv4 VS IPv6
El espacio IPv4 es un campo de 32 bits y tiene mas de 4 mil millones de direcciones únicas.
IPv6 fue creado para resolver esta limitación y tiene un campo de 128 bits (340 sextillones de direcciones).

## Dominios de Primer Nivel
Son aquellos que se observan separados por puntos. La ultima palabra en un dominio representa el Dominio de primer nivel. La segunda es el Dominio de Segundo Nivel. **.com**, **.edu**, **.co.uk**

## Registrars de Dominios
Como todos los Dominios deben de ser únicos, es necesario un control, una organización para evitar duplicados. Los Registrars de Dominios son autoridades que asignan nombres de dominios son autoridades que asignan nombres de dominios. Estos dominios son registrados a su vez en InterNIC, un servicio de ICANN, el cual asegura que no haya dominios duplicados. Cada dominio queda registrado en una base de datos central llamada WhoIS.

## Registro SOA
Un registro de Inicio de Autoridad (SOA) es información de una zona DNS almacenada en la misma zona. Una zona DNS es una parte del dominio por la cual un único servidor DNS es responsable. Cada zona contiene un único registro SOA.
El registro SOA posee información sobre:
* Nombre del servidor que provee los datos para la zona.
* Administrador de la zona.
* Versión actual del archivo de datos.
* Cantidad de segundos que un servidor de nombres secundarios debe esperar antes de requerir actualizaciones.
* Cantidad de segundos que un servidor de nombres secundario debe esperar antes de reintentar una transferencia de zona fallida.
* Máxima cantidad de segundos en la que un servidor de nombres secundario puede usar la información antes de que expire o sea necesario actualizarla.
* Numero de segundos por defecto para el archivo de tiempo de vida en registros de recursos.

# Registro A
Es el registro DNS fundamental. El registro A es utilizado para traducir el nombre del dominio a la direccion IP.

# TTL
Periodo de tiempo en el cual un registro DNS es almacenado en caché (tanto en el servidor como en una PC local) es igual al valor en segundos del "Tiempo de Vida" (TTL). Mientras mas bajo sea el valor, mas rápido se propagaran los cambios en los registros DNS a lo largo dela red.

# CNAMES
Un Nombre Canónico puede ser utilizado para redirigir un dominio hacia otro. 

# Registros Alias
Son utilizados para conectar conjuntos de registros de recursos en una zona a Balancedores de Carga Elasticos, distribuciones CloudFront o contenedores S3 configurados como paginas webs.
Los registros Alias funcionan de modo similar a un registro CNAM en cuanto a que pueden redirigir un nombre DNS hacia otro nombre DNS.
Un CNAME no puede ser usado para un dominio de primer nivel, debe ser un Registro A o un Alias.
Conjuntos de Registros Alias pueden ahorrar tiempo porque Amazon Route53 reconoce automáticamente cambios en los registros originales a los que hace referencia los registros Alias.