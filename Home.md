# Informe de actividad de hilos

En el presente informe se va a presentar el proceso realizado para ejecutar transacciones de una cuenta a otra a través de 30 hilos concurrentes.

## Crear la API en Spring Boot Java

A través de la plataforma de _Spring initializr_, se genera el proyecto en Gradle con la arquitectura REST, para después crear la estructura de servicios, entidades, controlador y repositorios, como se observa en la siguiente imagen:

![image](https://github.com/user-attachments/assets/9d874fca-9d69-4cbb-a43d-48f07c25a0ef)

##### Fig 1. Captura de proyecto spring boot java.

## Crear la base de datos y las tablas

Para esta parte se ha decidido crear la base de datos en postgreSQL de la plataforma railway, en la que crearon las siguientes tablas:

![WhatsApp Image 2025-04-04 at 8 11 47 PM](https://github.com/user-attachments/assets/fd723e05-ba75-4298-a105-394dc412f50a)

##### Fig 2. Captura de la tabla cuenta en railway.

![WhatsApp Image 2025-04-04 at 8 12 32 PM](https://github.com/user-attachments/assets/658bb2c3-d80a-4f1f-9144-ae506f919d3e)

##### Fig 3. Captura de la tabla transacción en railway.

## Diseñar la lógica del sistema

En primer lugar, se definen las entidades de Cuenta y Transacción

![image](https://github.com/user-attachments/assets/156785cf-d86b-4608-8c54-f144c8e52d38)

##### Fig 4. Entidad cuenta 

![image](https://github.com/user-attachments/assets/f84d717c-e88b-4ba0-aaa1-686100a24607)

##### Fig 5. Entidad transacción

Como se puede observar en la figura 4 y 5, la relación de las tablas está estructurada de forma que cada cuenta tiene muchas transacciones, tanto en origen como destino. En la figura 6, se puede observar el uso del bloqueo pesimista de escritura, lo cual significa que cuando una cuenta es consultada, ninguna otra transacción puede leerla ni modificarla hasta que esta transacción termine, por otro lado, se define un timeout de espera para el bloqueo, que en este caso son 500 milisegundos o medio segundo de tiempo de espera para obtener el bloqueo antes de fallar. Finalmente, se consulta a nivel de JPA los datos por su id, esto con el fin de manejar las direcciones de origen y destino de las transacciones.

![image](https://github.com/user-attachments/assets/ce96a5e8-ac56-4547-9f1f-03c79c69b1a5)

##### Fig 6. Repositorio de cuenta.

![image](https://github.com/user-attachments/assets/4dcc9d6c-19a0-4839-b308-c379010567b7)

##### Fig 7. Captura de TransferenciaWorker

### Manejo de concurrencia

Para evitar que dos operaciones accedan de forma simultánea a las mismas cuentas en la base de datos, este componente implementa un sistema de bloqueo por cuenta. Antes de realizar una transferencia, este sistema se asegura de que ningún otro hilo pueda modificar las cuentas involucradas en ese momento. Esto se logra utilizando un Hashmap que asocia un Lock a un id de la tabla de cuenta, este Lock tiene como función asegurar que solo un hilo pueda modificar esa cuenta en un momento determinado. De esta manera, si varias solicitudes intentan acceder a la misma cuenta simultánea, el sistema las organiza para que cada una espere su turno, evitando así errores de solicitudes incompletas. Cabe destacar que a cada cuenta involucrada en la operación se le asigna un Lock. Gracias a esta estructura, previo a la ejecución de cualquier acción sobre una cuenta, el sistema obtiene y asegura su Lock. Esto garantiza que las operaciones se ejecuten de manera segura, evitando conflictos o modificaciones simultáneas que puedan comprometer la integridad de los datos.


![image](https://github.com/user-attachments/assets/1211c738-09c1-464f-9ea2-1aade258f8c1)

##### Fig 8. Componente Transferencia Worker

## Configuración de Hikari

![image](https://github.com/user-attachments/assets/8592198d-b0f1-4381-bec3-c6c80019333f)

##### Fig 9. Archivo "properties" 

* **maximum-pool-size=30: ** Permite hasta 30 conexiones simultáneas a la base de datos.

* **connection-timeout=30000** Espera 30 segundos máximo al solicitar una conexión.

* **keepalive-time=15000: ** Envía una "señal de vida" periódica a la base de datos cada 15 segundos para mantener activas las conexiones del pool.

Las configuraciones descritas anteriormente resumen la configuración realizada en Hikari para encontrar la configuración óptima para la ejecución de las transacciones con los 30 hilos.












