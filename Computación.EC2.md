Amazon Elastic Compute Cloud (Amazon EC2) es un servicio web que proporciona capacidad de computo con tamaño modificable en la nube. Amazon EC2 reduce el tiempo necesario para obtener y arrancar nuevas instancias de servidor en cuestión de minutos, lo que permite escalar rápidamente la capacidad, ya sea aumentándola o reduciéndola, según cambien sus necesidades.
Amazon EC2 cambia el modelo economico de la informatica, ya que solo tendras que pagar por la capacidad que realmente utilices. Amazon EC2 proporciona a los desarroladores las herramientas necesarias para crear aplicaciones resistentes a errores y para aislarse de los casos de errores más comunes.

## Opciones de EC2
* Bajo Demanda - Te permite pagar un cargo fijo por hora sin compromisos a largo plazo.
* Reservada - Te permite comprar anticipadamente capacidad de computación y un descuento significativo en el precio. Tienes de 1 y 3 años para elegir.
* Subasta - Permite que apuestes hasta cuanto pagas por una instancia por hora y si hay disponible la tienes para ti. No te asegura disponibilidad todo el tiempo.

## Tipos de Instancias EC2 (DIRTMCG)
* D- Densidad
* I- IOPS
* R- RAM
* T- T2 Micro, barato para usos generales
* M- Main, uso general, es el más utilizado
* C- Computo
* G- Gráficas.

## Que es EBS? (Almacenamiento Elástico de Bloque)
Amazon EBS le permite crear volúmenes de almacenamiento y adjuntarlo a instancias de Amazon EC2. Una vez adjuntados, puede crear un sistema de archivos sobre estos volúmenes, ejecutar una base de datos o darles cualquier otro uso que le daría un dispositivo de bloques. Los volúmenes de Amazon EBS se colocan en una zona de disponibilidad especifica, donde se replican automáticamente para protegerlo de errores de componentes individuales.

### Tipos de Volúmenes EBS
* Propósito General SSD (GP2)
** Diseñado para tener 99.9% de disponibilidad.
** 3 IOPS por GB y hasta 10000 IOPS y la posibilidad de ir hasta 3000 IOPS por periodos cortos de tiempo en volúmenes por debajo de 1GB.
* IOPS Aprovisionado SSD (IO1)
** Diseñado para aplicaciones con uno intensivo de E/S, como base de datos NoSQL o relacionales grandes Úsalas si necesitas mas de 10000 IOPS.
* Magnético (Standard)
** El menor costo por GB de todos los tipos de volúmenes EBS. Los volúmenes magnéticos son ideales para trabajos donde los datos son accedidos de manera infrecuente y aplicaciones donde el costo de almacenamiento es importante.


# Grupos de Ubicación EC2
Un grupo de ubicación es una agrupación lógica de instancias dentro de una sola zona de disponibilidad. El uso de grupos de colocación permite que las aplicaciones trabajen en una baja latencia para aplicaciones que se benefician de baja latencia de red, alto rendimiento de la red o ambos.
Un grupo de ubicación no se puede dividir en múltiples zonas de disponibilidad.
El nombre debe ser único dentro de tu cuenta de AWS.
Solo cierto tipo de instancias pueden lanzarse en un grupo de disponibilidad (Optimizadas para computación, memoria, almacenamiento,GPU).
AWS recomienda instancias homogéneas dentro de un grupo de ubicación.
No puedes unir grupos de ubicación.
No puedes mover una instancia existente a un grupo de ubicación.
Puedes crear una AMI de una instancia existente y luego lanza una instancia desde la AMI en un grupo de ubicación.