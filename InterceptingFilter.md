##Intercepting Filter

###Problema:

Se desea interceptar y manipular una petición y una respuesta antes y después de que la solicitud sea procesada.

###Necesidades:

1. Quieres centralizado un procesamiento común a través de las solicitudes, como por ejemplo la comprobación del esquema de codificación de datos de cada solicitud, registro de información acerca de cada solicitud, o compresión de una respuesta de salida.
1. Quieres pre/post  procesar  componentes débilmente acoplados con los servicios básicos de petición de manejo para facilitar la adición discreta y remoción.
1. Quieres pre y componentes de procesamiento posterior independientes el uno del otro y autónomo para facilitar su reutilización.

###Solución:

Use un filtro Interceptar como filtro _pluggable_ para pre/post procesamiento de peticiones y respuestas. Un gerente de filtro combina menos vinculados filtros en una cadena, la delegación de control para el filtro adecuado. De esta manera, puede agregar, eliminar y combinar estos filtros en varias formas sin cambiar el código existente.

###Diagrama de Clases

![](http://corej2eepatterns.com/Patterns2ndEd/images/IFMainClass.gif)

###Diagrama de Secuencia

![](http://corej2eepatterns.com/Patterns2ndEd/images/IFMainSeq.gif)

