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

Como se puede observar en la figura 4 y 5, la relación de las tablas está estructurada de forma que cada cuenta tiene muchas transacciones, tanto en origen como destino.









