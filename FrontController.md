##Front Controller

###Problema

¿Quieres un punto de acceso centralizado para el manejo de la solicitud la capa de presentación.

###Efectivo

1. Se quiere evitar la lógica de control duplicado.
1. Se quiere aplicar la lógica común a varias solicitudes.
1. Se quiere separar la lógica de procesamiento del sistema desde el punto de vista.
1. Se quiere centralizar los puntos de acceso controlados en su sistema.

###Solución

Utilice Front Controller como el punto inicial de contacto para el manejo de todas las solicitudes relacionadas. El Controlador Frontal centraliza la lógica de control que de otro modo podrían ser duplicado, y gestiona las actividades clave de manejo de solicitud.

###Diagrama de Clases

![](http://corej2eepatterns.com/Patterns2ndEd/images/IFMainClass.gif)

###Diagrama de Secuencia

![](http://corej2eepatterns.com/images/FCMainSeq.gif)