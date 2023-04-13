# REST API: Representational state transfer

Es una API que usa HTTP (GET/POST/...) para la comunicación con servicios web.

Debe cumplir con ciertas restricciones. Como:

* Client-server architecture: El cliente es responsable por la interfase del usuario y el servidor es responsable del backend y del almacenamiento de datos. Ambos son independientes y c/u puede ser reemplazado.

* Stateless/Sin estado: No se almacencn datos del cliente en el lado del servidor. El estado de la session se almacena en el lado del cliente.

* Cacheable:  los clientes pueden almacenar en caché las respuestas del servidor para mejorar el rendimiento.


_**Desde el punto de vista de Python, REST API puede ser vista como una fuente de datos localizada en una dirección de internet a la que se puede acceder de una cierta manera a traves de librerias.**_