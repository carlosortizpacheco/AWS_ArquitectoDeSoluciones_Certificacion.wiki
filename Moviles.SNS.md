El servicio de Notificación Simple de Amazon (SNS) es un servicio web que facilita la configuración, operación y envío de notificaciones desde la nube. Le provee a los desarrolladores una plataforma altamente escalable, flexible y económica para publicar mensajes de una aplicación entregándolos inmediatamente a los suscriptores o a otras aplicaciones.
Envía notificaciones a dispositivos Apple, Google, FireOS y Windows, así como también dispositivos Android en China a través de Baidu Cloud Push.
Ademas de enviar notificaciones directamente a dispositivos móviles, SNS también puede enviar notificaciones vía SMS o email, hacia colas SQS, o cualquier terminal HTTP. Las notificaciones SNS también pueden disparar funciones Lambda. Cuando un mensajes es publicado en un tópico SNS con una función Lambda suscrita, la función es invocada con el contendido del mensaje publicado. La función Lambda recibe el contenido del mensaje como un parámetro de entrada y puede manipular la información del mensaje, publicar el mensaje en otros tópicos SNS o enviar el mensaje a otros servicios AWS.
SNS permite agrupar múltiples receptores utilizando tópicos. Un tópico es un "punto de acceso" que permite a los receptores subscribirse dinamicamente a copias idénticas de la misma notificación. Un tópico puede soportar entregas a múltiples tipos de terminales -- Por ejemplo, se pueden agrupar los recipientes de iOS, Android y SMS. Cuando se publica un tópico, SNS envía copias del mensaje formateadas correspondientemente a cada suscriptor.
Para prevenir perdida de datos, todos los mensajes publicados en SNS son almacenados de forma redundante a traves de múltiples zonas de disponibilidad.

## Beneficios de SNS
Distribución instantánea, basada en "push" (sin sondeo).
API's simples y una integración fácil con las aplicaciones.
Entrega flexible de mensajes a través de múltiples protocolos de transporte.
Económico, sin costos por adelantado y con un modelo de pagos según el uso.
La consola de administración AWS ofrece una interfaz simple.
