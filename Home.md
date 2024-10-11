# Mychat-2024 Wiki
Por: Emanuel Patiño, Miguel Vásquez & Tomás Pineda

Esta wiki se utilizara para mantener control de los hitos y objetivos a lo largo del las dos semanas que tenemos para desarrollar el proyecto.

## Introducción

  En el contexto actual de la tecnología de la información, la comunicación en tiempo real entre usuarios es esencial. Este proyecto desarrolló una aplicación de chat utilizando el modelo cliente/servidor, donde se implementó un protocolo de capa de aplicación que facilitó la interacción entre múltiples clientes a través de un servidor central. La aplicación de chat es capaz de gestionar la comunicación en tiempo real, permitiendo que los usuarios envíen y reciban mensajes de manera eficiente y efectiva. A través de este desarrollo, se abordó el diseño y la implementación de aplicaciones concurrentes en red. Para ello, se empleó la API Sockets, lo que permitió establecer un protocolo de comunicaciones que facilitó la interacción entre la aplicación cliente y la aplicación servidor.

## Objetivos del proyecto

- Desarrollamos una aplicación de chat cliente/servidor, implementando tanto el lado del cliente como el del servidor, utilizando un protocolo de comunicación diseñado específicamente para este proyecto.

- Implementamos un protocolo de capa de aplicación que permitió la transmisión de mensajes de texto entre el cliente y el servidor. Este protocolo es robusto y fácil de extender para futuras funcionalidades.

- Utilizamos la API de sockets para llevar a cabo la comunicación entre el cliente y el servidor, permitiendo el envío y recepción de datos de manera efectiva.

- Diseñamos el servidor para soportar múltiples conexiones concurrentes, permitiendo que diferentes clientes se comuniquen simultáneamente sin interferencias.

## Detalles de implementación
A continuación, se detallan algunos aspectos que se deben considerar para la realización de su proyecto.

- La aplicación fue escrita en el lenguaje C.
- Se debe utilizar la API de Berkeley.
- La aplicación servidor se debe desplegar y ejecutar en un servidor en la nube. Para esto, utilice la cuenta de AWS Academy.

## UML

## Maquina de estado finito

MEF del cliente: [MEF Cliente.pdf](https://github.com/user-attachments/files/17346011/MEF.Cliente.pdf)
MEF del servidor: [MEF Servidor.pdf](https://github.com/user-attachments/files/17346013/MEF.Servidor.pdf)


## TCP vs UDP
   Primeramente debemos que ponernos en un contexto de que es cada uno y donde funcionan, el debate se presenta ya que son los protocolos de capa de transporte que gestionará la transmisión de datos entre la aplicación. Por un lado TCP es un protocolo orientado a la conexión, que establece una conexión estable entre dos puntos antes de transmitir datos. Proporciona entrega garantizada, orden de los datos y corrección de errores. Esto lo hace adecuado para aplicaciones donde la fiabilidad es crítica. En contraparte UDP no es orientado a la conexión, implemente envía datagramas sin asegurarse de que lleguen a su destino o en el orden correcto. Es más rápido pero no garantiza la entrega de los datos, siendo útil en aplicaciones donde la pérdida ocasional de paquetes es aceptable (Ejemplos claros los video juegos o plataformas de video en vivo). 

   Hablando en términos más puntuales tendríamos para soportar nuestra aplicación mediante  Sockets Stream (TCP) o Datagram Sockets (UDP). Ahora si partimos de que cada tipo respeta las funcionalidades mencionadas anteriormente de acuerdo a cada protocolo, decidimos que el uso de Stream Socket(TCP) es más apropiado:
1. Orientación a la Conexión: Los Stream Sockets (TCP) aseguran que exista una conexión estable antes de enviar o recibir cualquier mensaje. Esto garantiza que ambos clientes estén conectados de manera segura, lo cual es crucial en un chat donde los usuarios deben saber que sus mensajes serán entregados.

2. Entrega Garantizada: En un chat, es vital que cada mensaje enviado por un usuario llegue a su destinatario sin pérdida. TCP se encarga de retransmitir cualquier mensaje perdido, mientras que con UDP, los mensajes podrían perderse sin que el usuario se dé cuenta, lo que afectaría negativamente la experiencia de la conversación.

3. Integridad y Orden de los Mensajes: Con TCP, los mensajes se entregan en el mismo orden en el que fueron enviados, lo cual es esencial para mantener la coherencia de una conversación. UDP, por su naturaleza, no garantiza el orden, lo que podría desorganizar los mensajes y hacer confusa la comunicación entre los usuarios.

4. Congestión de Errores y Control: TCP tiene mecanismos para la detección de errores y ajuste dinámico de la tasa de envío en función de la congestión de la red. Esto permite que los mensajes sean transmitidos de manera confiable, incluso en redes con fluctuaciones. Esto es crucial para asegurar que la experiencia de chat sea fluida y sin interrupciones, algo que no se podría garantizar con UDP.

5. Evitar Complejidad Adicional en la Implementación: El uso de Stream Sockets (TCP) simplifica el desarrollo de la aplicación. Al utilizar UDP, tendríamos que implementar manualmente funciones de reenvío de paquetes, control de errores y garantizar el orden de los mensajes. Con TCP, estas funciones vienen integradas, lo que facilita el desarrollo y mantenimiento del sistema.

## Aspectos logrados y No logrados

## Conclusiones

## Referencias

https://beej.us/guide/bgnet/

https://www.geeksforgeeks.org/tcp-server-client-implementation-in-c/
