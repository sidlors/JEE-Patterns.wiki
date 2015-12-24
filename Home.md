##Welcome to the JEE-Patterns wiki!
###Relaciones patrón J2EE Nota:

Consulte el Patrón Relaciones Diagrama al leer el siguiente texto. 

**Interceptar filtro** intercepta las peticiones entrantes y las respuestas salientes y aplica un filtro. Pueden ser añadidos y eliminados de una manera declarativa, lo que les permite ser aplicados discretamente en una variedad de combinaciones Estos filtros. Después de este pre-procesamiento y / o post-proceso se ha completado, el filtro final en los vectores de grupo de control al objeto de destino inicial. Para una solicitud entrante, esto es a menudo un controlador frontal, pero puede ser una vista. 

**Front Controller** es un contenedor para mantener la lógica de procesamiento común que ocurre dentro de la capa de presentación y que de lo contrario pueden ser colocados erróneamente en una vista. Un controlador maneja las solicitudes y gestiona la recuperación de contenido, la seguridad, la vista de la gestión, y la navegación, delegando en un componente Dispatcher para despachar a una vista. 

**Controlador de Aplicación** centraliza el control, la recuperación, y la invocación de vista y el procesamiento de comandos. Mientras que un controlador frontal actúa como un punto de acceso centralizado y un controlador para las solicitudes entrantes, el Controlador de aplicación es responsable de la identificación y la invocación de comandos, y para la identificación y el envío de puntos de vista. 

**Contexto Objeto** encapsula estado de forma independiente del protocolo para ser compartido a través de su aplicación. Usando Contexto Objeto hace la prueba más fácil, lo que facilita un entorno de prueba más genérica con la dependencia reducida en un contenedor específico. 

**View Helper** fomenta la separación de código relacionado con el formato, desde otra lógica de negocio. Se sugiere el uso de componentes auxiliares para encapsular la lógica relativa a iniciar la recuperación de contenido, validación y adaptación y formatear el modelo. 

El componente Ver queda entonces para encapsular el formato de presentación. Componentes auxiliares normalmente delegan en los servicios de negocio a través de un Delegado de negocios o un servicio de aplicación, mientras que un punto de vista puede estar compuesto por varios subcomponentes para crear su plantilla. Ver Composite sugiere componer una visión desde numerosas piezas atómicas. Múltiples puntos de vista más pequeñas, tanto estáticos como dinámicos, se monté para crear una sola plantilla. El servicio a los patrones de trabajadores y Dispatcher View representan una combinación común de otros patrones del catálogo. Los dos modelos comparten una estructura común, que consiste en un controlador de trabajar con un despachador, vistas y ayudantes. Service to Worker y Dispatcher View tienen roles participantes similares, pero difieren en la división del trabajo entre esas funciones. A diferencia de Service to Worker, Dispatcher View aplaza procesamiento negocio hasta la vista de procesamiento se ha realizado. 


**Business Delegate** reduce el acoplamiento entre niveles remotas y proporciona un punto de entrada para acceder a servicios remotos en la capa de negocio. Un Business Delegate podría también datos como sea necesario de caché para mejorar el rendimiento. Un Business Delegate encapsula una fachada de sesión y mantiene una relación de uno a uno con ese período de sesiones de fachadas. Un servicio de aplicación utiliza un Business Delegate para invocar un Session Facade.

**Servicio de localización** encapsula los mecanismos de aplicación para buscar los componentes de servicios de negocios. Un Business Delegate utiliza un localizador de servicio para conectarse a un Session Facade. Otros clientes que necesitan para localizar y conectarse a la sesión de fachadas, otros servicios de negocios de nivel, y servicios web pueden utilizar un Service Locator. 

**Sesión Fachada** proporciona servicios de grano grueso a los clientes al ocultar la complejidad de las interacciones de servicios empresariales. Un Session Facade podría invocar varias implementaciones de servicios de aplicaciones o Business Objects. Una fachada de sesión también puede encapsular un Value List Handler. 

**Application Service** centraliza y agregados comportamiento para proporcionar una capa uniforme de servicio a los servicios de nivel empresarial. Un servicio de aplicación podría interactuar con otros servicios o Business Objects. Un servicio de aplicación puede invocar otros servicios de aplicación y crear así una capa de servicios en su aplicación. 

**Business Object** implementa el modelo de dominio conceptual utilizando un modelo de objetos. Business Objects por separado los datos de negocio y la lógica en una capa separada en la aplicación. Business Objects suelen representar objetos persistentes y pueden ser transparente persistieron usando Dominio tienda. Entidad Compuesta implementa un objeto de negocio utilizando beans de entidad local y POJOs. Cuando se implementa con la persistencia gestionada por bean, una entidad compuesta utiliza Data Access Objects para facilitar la persistencia. 

El patrón **Transfer Object** ofrece las mejores técnicas y estrategias para el intercambio de datos a través de los niveles (es decir, a través de los límites del sistema) para reducir la sobrecarga de la red, reduciendo al mínimo el número de llamadas para obtener datos de otro nivel.

 El **Transfer Object Assembler** construye un Transfer Object compuesto de varias fuentes. Estas fuentes podrían ser componentes EJB, objetos de acceso a datos, u otros objetos Java arbitrarias. Este patrón es más útil cuando el cliente necesita obtener datos para el modelo de aplicación o una parte del modelo.

El **Value List Handler** utiliza el patrón iterador GoF para proporcionar servicios de ejecución de consultas y procesamiento. El Value List Handler almacena en caché los resultados de la ejecución de la consulta y volver subconjuntos del resultado a los clientes a lo solicitado. Mediante el uso de este patrón, es posible evitar los gastos generales asociados con la búsqueda de un gran número de beans de entidad. El Value List Handler utiliza un objeto de acceso a datos para ejecutar una consulta y obtener los resultados de un almacén persistente. Data Access Object permite bajo acoplamiento entre los niveles comerciales y de recursos. 

**Data Access Object** encapsula toda la lógica de acceso a datos para crear, recuperar, eliminar y actualizar datos de un almacén persistente. Data Access Object utiliza Transferencia de objetos para enviar y recibir datos. Service Activator permite el procesamiento asincrónico en sus aplicaciones empresariales utilizando JMS. 

Un **Service Activator** puede invocar servicios de aplicaciones, Sesión de fachadas o Business Objects. También puede utilizar varios activadores de servicio para proporcionar el procesamiento asincrónico paralelo para tareas de larga ejecución. 

**Dominio tienda** ofrece un poderoso mecanismo para implementar la persistencia transparente para su modelo de objetos. Combina y conecta varios otros patrones, incluyendo objetos de acceso a datos. 

**Web Service Broker** expone y corredores de uno o más servicios en su aplicación a los clientes externos como un servicio web usando XML y protocolos web estándar. Un servicio web Broker puede interactuar con servicios de aplicaciones y Sesión de fachadas. Un corredor de servicio Web utiliza uno o más activadores de servicio para llevar a cabo el procesamiento asincrónico de una solicitud