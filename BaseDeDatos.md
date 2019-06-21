## Tipos de Bases de Datos Relacionales
* SQL Server 
* Oracle
* MySQL Server
* Aurora
* MariaDB

## Almacén de Datos?
Usado para inteligencia de negocios. Herramientas como Cognos, Jaspersoft, Servicios de Reportes de SQL Server, Oracle Hyperion, SAP, NetWeaver.

Usado para obtener conjuntos de datos grandes y complejos. Usualmente usado por la gerencia para consultar datos (Actual comportamiento VS Objetivos).

## OLTP VS OLAP
Procesamiento de Transacciones en Linea (OLTP) se diferencia de OLAP (Procesamiento de Análisis en Linea) en términos de los tipos de consultas a realizar.

## Que es ElastiCache ?
Es un servicio web que hace simple el despliegue, la operación y el escalado de cache en memoria en la nube.
El servicio mejora el desempeño de aplicaciones web permitiéndote que obtengas información de caches rápidos, controlados y en memoria en vez de depender enteramente de bases de datos lentas basadas en discos. ElastiCache soporta dos motores de cacheo en memoria de código abierto.
* Memcached
* Redis

## Que es DMS ?
Significa Servicio de Migración de Bases de Datos. Te permite migrar tu base de datos de producción a AWS. Una vez que la migración se ha iniciado, AWS maneja toda la complejidad del proceso de migración como la transformación de los datos, compresión y transferencia en paralelo ( para transferencias de datos más rápidas) mientras que asegura que los datos que cambian en la base de datos de origen durante el proceso de migración sean automáticamente replicados al destino. La herramienta de conversión de esquema, convierte el esquema de la base de datos de origen y la mayoría de código a medida, como vistas, procedimientos almacenados y funciones a un formato compatible con la base de datos.

## Resguardos Automáticos
Hay dos tipos diferentes de copias de seguridad para AWS. Las copias de seguridad de base de datos automatizada e instantáneas.
Las copias de seguridad automatizadas te permiten recuperar tu base de datos a cualquier punto en el tiempo dentro de un "periodo de retención". Periodo de retención puede ser entre uno y 35 días. Las copias de seguridad automatizada tomara una instantánea diaria completa y también almacenara los registros de transacciones durante todo el día. Cuando se realiza una recuperación, AWS elegirá primero la copia de seguridad más reciente, para luego aplicar los registros de transacciones correspondientes a ese día. Esto le permite hacer una recuperación en un punto en el tiempo de hasta un segundo, dentro del periodo de retención.

## Resguardos Automáticos
Las copias de seguridad automatizadas son activadas por defecto. Los datos de copia de seguridad se almacenan en S3 y se obtiene el espacio de almacenamiento libre al igual al tamaño de tu base de datos. Así que si tienes una instancia RDS de 10 GB obtendrás 10GB de almacenamiento.

Las copias de seguridad se toman dentro de una ventana definida. Durante la ventana de resguardo de seguridad, la E/S puede ser suspendida, mientras que tus datos están siendo respaldados y puedes experimentar latencia elevada.

## Instantaneas
Las instantaneas se realizan de forma manual (es decir, son iniciadas por el usuario). Se almacenan incluso despues de eliminar la instancia original RDS, a diferencia de las copias de seguridad automatizadas.

## Restauración de un Resguardo.
Cada vez que restauras una copia de seguridad, ya sea automática o manual de una instantánea, la versión restaurada de la base de datos sera una nueva instancia RDS con un nuevo enlace de conexión.

## Cifrado 
Cifrado en REST es compatible con MySQL, Oracle, SQL Server, PostgreSQL y MariaDB. La encriptación se realiza utilizando el servicio AWS KMS. Una vez que la instancia de RDS se cifra los datos almacenados en REST en el almacenamiento subyacente esta cifrado, al igual que sus copias de seguridad automatizadas, replicas de lectura e instantáneas.
No se admite en la actualidad, el cifrado de una DB de una instancia existente, tienes que crear una nueva instancia de base con el cifrado activado y migrar los datos a ella.

## Que es RDS Multi-AZ?
Te permite tener una copia exacta de la base de datos de producción en una zona de disponibilidad. AWS se encarga dela replicación por vos, por lo que cuando escribes en la base de datos de producción, esta escritura automáticamente se sincronizara con la base de datos en modo de espera.

En el caso de un mantenimiento planificado de la base de datos, falla de una instancia, o una caída de una zona de disponibilidad, Amazon RDS conmutara automáticamente a la que esta en modo de espera para que las operaciones de bases de datos puedan reanudarse rápidamente sin intervención humana.
Solo se utiliza para la recuperación ante desastres. No se utiliza para mejorar el rendimiento. Para la mejora de rendimiento se necesita réplicas de lectura.

## Que es una Replica de Lectura ?
Te permiten tener una  única copia de lectura de datos de producción. Esto se logra mediante el uso de la replicación asíncrona de la instancia de RDS primaria a la replica de lectura. Usa Replicas de lectura de bases de datos principalmente para trabajos de lectura muy pesados.

## Bases de Datos con Réplica de Lectura
Utilizada para Escalado No para DR.
Debes de tener copias de seguridad automáticas habilitadas para implementar una replica de lectura.
Puedes tener hasta 5 replicas de lectura de la base de datos.
Puedes tener replicas de replicas de lectura (cuidado con la latencia).
Cada replica de lectura tendrá su propio punto DNS de conexión.
No se puede tener replicas de lectura que tienen Multi-AZ.
Puede crear replicas de bases de datos Multi-AZ.
Replicas de Lectura pueden ser promovidas como bases de datos principales, Esto rompe la Replicación.

## DynamoDB VS RDS
DynamoDB ofrece "botón" de escalamiento, lo que significa que puedes escalar tu base de datos sobre la marcha, sin ningún tiempo de inactividad.
En RDS no es tan fácil y por lo general tienes que usar un tamaño mas grande o agregar una réplica de lectura.
