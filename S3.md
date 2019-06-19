S3 provee almacenamiento seguro, durable y altamente escalable a los developers y equipos de IT.
Amazon S3 es fácil de usar, con una simple interfaz de servicios web para almacenar y descargar cualquier cantidad de datos desde cualquier ubicación en la web.
S3 es un lugar seguro para almacenar tus archivos.
Es almacenamiento basado en OBJETOS.
Los datos son repartidos a tráves de múltiples dispositivos e instalaciones.
Los archivos pueden ocupar desde 1 Byte hasta 5 TB.
Almacenamiento ilimitado.
Archivos almacenados en contenedores.
S3 es un espacio de nomenclatura universal, es decir, los nombres deben ser globalmente únicos.
S3 basado en objetos, los cuales consisten de:
* clave (nombre del objeto).
* valor (los datos en forma de secuencia de bytes).
* ID de la version (importante para el versionado).
* Metadata (Datos sobre los datos almacenados).
* Subrecursos
* Lista de Control de Acceso (ACL)
Amazon garantiza una disponibilidad del 99.9% para la plataforma S3.
Amazon garantiza una durabilidad del 99.99% para los datos en S3.
Disponibilidad de almacenamiento escalonado.
Administración del ciclo de vida.
Versionado.
Encriptación.
Protección de los datos utilizando ACL y Politicas de sus contenedores.

## Clases de Almacenamiento
Con una disponibilidad del 99.99%, durabilidad del 99.99% y almacenamiento redundante a traves de multiples dispositivos en multiples instalaciones, esta diseñado para soportar la perdida de 2 instalaciones simultaneamente.
IA (Acceso Esporadico) - Para datos con acceso de baja frecuencia pero que requieren una rapida respuesta al momento de la lectura. Menor costo que S3, pero las descargas tienen un costo extra.
Almacenamiento de Redundancia Reducida - Diseñado para otorgar una disponibilidad de durabilidad del 99.99% de los OBJETOS a lo largo de un periodo anual determinado.
Glaciar - De muy bajo costo, pero solo para archivado. Demora entre 3 y 5 hrs restaurar la información desde Glaciar. El costo puede comenzar apenas $0.01 por GB por mes, y esta optimizado para datos de acceso esporadico.

## Costos

Los costos son con base en:
* Almacenamiento
* Lecturas
* Cotización de Transferencia de Datos.

## Versionado
Almacena todas las versiones de un OBJETO (incluyendo todas las escrituras e inclusive si eliminas un OBJETO).
Excelente herramienta de backup.
Una vez habilitado no puede ser deshabilitado, solo suspendido.
Se integra con las reglas del Ciclo de Vida.
La característica de borrado MFA del versionado puede ser utilizada para incorporar una capa adicional de seguridad.
La replicación de Región Múltiple require el versionado habilitado en el contenedor de origen.