### Juan Diego Campo
### Juan Sebastián Ayala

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

![image](https://github.com/user-attachments/assets/44402421-e614-470b-9135-8aa9c4fa7814)

##### Fig 7. Cuenta Service.

En la anterior imagen se observa como se establece en la línea 13 los 30 hilos simultáneos para la ejecución.

### Manejo de concurrencia

Para evitar que dos operaciones accedan de forma simultánea a las mismas cuentas en la base de datos, este componente implementa un sistema de bloqueo por cuenta. Antes de realizar una transferencia, este sistema se asegura de que ningún otro hilo pueda modificar las cuentas involucradas en ese momento. Esto se logra utilizando un Hashmap que asocia un Lock a un id de la tabla de cuenta, este Lock tiene como función asegurar que solo un hilo pueda modificar esa cuenta en un momento determinado. De esta manera, si varias solicitudes intentan acceder a la misma cuenta simultánea, el sistema las organiza para que cada una espere su turno, evitando así errores de solicitudes fallidas. Cabe destacar que a cada cuenta involucrada en la operación se le asigna un Lock. Gracias a esta estructura, previo a la ejecución de cualquier acción sobre una cuenta, el sistema obtiene y asegura su Lock. Esto garantiza que las operaciones se ejecuten de manera segura, evitando conflictos o modificaciones simultáneas que puedan comprometer la integridad de los datos. Sin embargo, es importante destacar que esta estructura propuesta no bloquea todos los hilos del sistema, pues solo lo hace con aquellos que intentan acceder a la misma cuenta simultáneamente.

![image](https://github.com/user-attachments/assets/1211c738-09c1-464f-9ea2-1aade258f8c1)

##### Fig 8. Componente Transferencia Worker

## Configuración de Hikari

![image](https://github.com/user-attachments/assets/8592198d-b0f1-4381-bec3-c6c80019333f)

##### Fig 9. Archivo "properties" 

* **maximum-pool-size=30: ** Permite hasta 30 conexiones simultáneas a la base de datos.

* **connection-timeout=30000** Espera 30 segundos máximo al solicitar una conexión.

* **keepalive-time=15000: ** Envía una "señal de vida" periódica a la base de datos cada 15 segundos para mantener activas las conexiones del pool.

* **prepStmtCacheSize=250: ** El pool puede almacenar hasta 250 sentencias preparadas por conexión.

Las configuraciones descritas anteriormente resumen la configuración realizada en Hikari para encontrar la configuración óptima para la ejecución de las transacciones con los 30 hilos. Estas configuraciones fueron ajustadas con base en numerosas pruebas de ejecución de los hilos.

## Visualización de gráficas en newrelic

Para poder realizar las gráficas sobre el comportamiento de Java y la base de datos , fue necesario incluir el archivo newrelic.jar en una carpeta dentro del proyecto, además de realizar la configuración del uso de la plataforma a través del archivo newrelic.yml, de esta forma, ya se podrían generar las gráficas en el dashboard proporcionado por la plataforma.

### Base de datos

![image](https://github.com/user-attachments/assets/9ea9ffd9-f162-43bb-b626-dc278810ccd0)

##### Fig 10. Gráfica de uso de la base de datos en newrelic.

![WhatsApp Image 2025-04-04 at 9 50 17 PM](https://github.com/user-attachments/assets/1cadd69b-be7d-43c7-87c6-d291e4113966)

##### Fig 11. Gráfica de uso de la CPU por la base de datos en railway.

![WhatsApp Image 2025-04-04 at 9 50 47 PM](https://github.com/user-attachments/assets/a5346f12-a02f-4902-bc30-3f425584acbb)

##### Fig 12. Gráfica de uso de la memoria por la base de datos en railway.

![WhatsApp Image 2025-04-04 at 9 51 16 PM](https://github.com/user-attachments/assets/5bc1a5e2-61b9-434d-8662-1e8bc0cc982e)

##### Fig 13. Gráfica de uso del network por la base de datos en railway.

Podemos ver en New Relic, el uso y consultas de la base de datos, pero podemos verlo de una forma más detallada el railway el uso de cpu, memoria y network que esta está usando, se puede resaltar como con esta configuración final el uso de cpu es moderado y estable.

### Comportamiento de hilos

![image](https://github.com/user-attachments/assets/44ecb8af-6a61-4aa8-9037-569544d1af7a)

##### Fig 14. Gráfica de consumo de tiempo de los hilos.

Teniendo en cuenta que "pool#thread#" representa los 30 hilos de las transacciones, se podría decir que la mayor parte del tiempo se dedica a la ejecución de los 30 hilos en paralelo, mientras que otros hilos como el de http-nio-#-Acceptor y el de http-nio-#-exec-# se encargan de aceptar y procesar solicitudes HTTP respectivamente.

A continuación se va a observar la evidencia de la correcta ejecución de los 30 hilos:

![WhatsApp Image 2025-04-04 at 8 12 32 PM (1)](https://github.com/user-attachments/assets/c8aacef6-6bcf-4ac3-9fbd-3837fa454df9)

##### Fig 15. Primeros registros de la tabla transacción de la base de datos.

![WhatsApp Image 2025-04-04 at 8 13 02 PM](https://github.com/user-attachments/assets/5d9fe0d7-3ce8-407d-8581-a71be8cbaf5a)

##### Fig 16. Últimos registros de la tabla transacción de la base de datos.

![WhatsApp Image 2025-04-04 at 8 11 47 PM (1)](https://github.com/user-attachments/assets/cc70fac4-6d23-4fa1-bfe8-e8f89ad4170e)

##### Fig 17. Tabla cuenta de la base de datos.


Como se puede observar en la figura 16 y 17, la hora marcada por la primera transacción indican las 2:47 PM, mientras que la última marcan las 3:02 PM, indicando así que la transacción con los 30 hilos se completó en aproximadamente 15 minutos. Se puede verificar que la transacción se realizó correctamente gracias a la figura 17, en la que se observa que la cuenta abc quedó con una cantidad de 0, mientras que la cuenta cbd quedó con 20000, siendo que inicialmente ambas cuentas tenían 10000, se rectifican las numerosas transacciones de una cuenta a otra.

### Gráfica de transacciones

![image](https://github.com/user-attachments/assets/48d4486a-6747-4006-9581-2f62901f5311)

##### Fig 18. Gráfica de transacciones.

![image](https://github.com/user-attachments/assets/f430a7e6-9b87-42a6-b82c-67257d3a68b5)

##### Fig 19. Gráfica de uso de memoria usada por las transacciones.

Gracias a la anterior gráfica se evidencian las transacciones realizadas en la aplicación por los hilos, si bien con transacciones con montos de a 5, se deberían presentar 2000 transacciones para pasar 10000 pesos de una cuenta a otra, se están observando casi 3000, pero esto se debe a que se iban realizando más pruebas sobre la base y la ejecución de los hilos al término de una transacción entera. Por otro lado cabe recalcar que las métricas indican un 0% de errores en las transacciones realizadas, demostrando así una buena gestión en la concurrencia.

## Conclusiones

Esta actividad presenta una implementación efectiva de concurrencia utilizando 30 hilos simultáneos para realizar transacciones entre 2 cuentas. Gracias al uso de bloqueos por cuenta con Lock y una configuración apropiada de Hikari en el "properties" para el manejo del pool de conexiones, se garantiza una correcta ejecución de las transacciones con los hilos. Las gráficas y las métricas realizadas en newrelic respaldan la eficiencia del sistema, mostrando un uso estable de recursos y un 0% de errores, lo que valida la correcta gestión de concurrencia en el sistema.
