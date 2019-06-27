El servicio de Flujo de Trabajo Simple de Amazon (SWF) es un servicio web que coordina el trabajo a través de componentes distribuidos de aplicaciones. Permite diseñar casos de uso como una serie coordinada de tareas para las aplicaciones, incluyendo procesamiento de multimedia, backends de aplicaciones web, flujos de trabajo de procesos de negocios y series analíticas. Las tareas son ejecuciones de varios pasos de procesos en una aplicación, las cuales pueden ser realizadas por código ejecutable, llamadas a un servicio web, acciones humanas y scripts.

## SWF VS SQS
SQS tiene un periodo de retención de 14 días, SWF hasta 1 año de ejecuciones de flujos de trabajo.
SWF presenta una API orientada a tareas, mientras que SWS ofrece una API orientada a mensajes.
SWF asegura que una tarea es asignada solo una vez y nunca duplicada. Con SQS es necesario administrar mensajes duplicados y posiblemente sea necesario asegurarse que un mensaje sea procesado solo una vez.
SWF lleva un registro de todas las tareas y eventos en una aplicación. Con SQS es necesario implementar un registro propio de la aplicación, especialmente si la misma utiliza múltiples colas.