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