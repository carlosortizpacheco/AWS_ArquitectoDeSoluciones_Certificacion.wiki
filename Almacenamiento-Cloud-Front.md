Una Red de Distribución de Contenido (RDC) es un sistema de servidores distribuidos que entregan paginas web (y otros contenidos web) a un usuario basándose en la ubicación geográfica del mismo, el origen de la pagina web y un servidor de distribución de contenido.

## Terminología Clave
Ubicación Limite - Es la ubicación donde el contenido sera almacenado en cache. Esto es para separar regiones AWS.
Origen - Desde donde se distribuirán todos los archivos de la RDC. Puede ser un contendedor S3, una instancia EC2, un Balanceador de Carga Elástico o Ruta53.
Distribución - Es el nombre dado a una colección de ubicaciones limite.

## Que es CloudFront?
Puede ser usado para distribuir una pagina web por completo, incluyendo contenido dinámico, estático, streaming e interactivo utilizando una red global de ubicaciones limite. Descargas del contenido son dirigidas automáticamente a la UL mas cercana, entregandolo con la mejor perfomance posible.
CloudFront esta optimizado para trabajar en conjunto con otros servicios de Amazon como S3, EC2, Balance ode Carga Elástico y Ruta53. Tambien trabaja sin problemas con cualquier servidor NO-AWS, el cual almacena las versiones originales y definitivas de los archivos.