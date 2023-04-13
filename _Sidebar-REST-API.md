REST API: Transferencia de estado representacional.

Es una API que utiliza solicitudes HTTP (GET/POST/..) para comunicarse con servicios web.

Debe cumplir con ciertas restricciones. Éstos son algunos de ellos:

* Client-server architecture : el cliente es responsable de la interfaz de usuario y el servidor es responsable del backend y el almacenamiento de datos. Cliente y servidor son independientes y cada uno de ellos puede ser reemplazado.

* Stateless/Sin estado: no se almacenan datos del cliente en el lado del servidor. El estado de la sesión se almacena en el lado del cliente.

* Almacenamiento en caché: los clientes pueden almacenar en caché las respuestas del servidor para mejorar el rendimiento.

_**Desde el lado de Python, la API REST se puede ver como una fuente de datos ubicada en una dirección de Internet a la que se puede acceder de cierta manera a través de ciertas bibliotecas.**_