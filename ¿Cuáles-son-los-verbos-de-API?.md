# ¿Qué son?
Los métodos o verbos HTTP son métodos de petición que se utilizan en las APIs REST para indicar la acción que quieres realizar para un recurso determinado.

## Verbos HTTP
* GET: Se utiliza para operaciones de solo lectura. No generan ningún cambio en el servidor.

* POST: Cambia la información de un recurso en el servidor. Puede o no devolver la información.

* PUT: Almacena información de un recurso en particular. Ejecutar esta operación varias veces no tiene efectos, ya que se esta almacenando la misma información sobre el recurso.

* PATCH: Actualiza algunos elementos del recurso, es como el método PUT pero, agregando en lugar de sustituirlo por completo.

* DELETE: Elimina un recurso especifico. Ejecutar esta operación múltiples veces no tiene ningún efecto.

## Códigos de estado
Al enviar o recibir mensajes con los métodos HTTP, se recibirá como respuesta un código de estado, es necesario conocer estos códigos para cerciorarse de que todo ha salido bien.

Estos son algunos de los más comunes:

* 200 (OK): Es el código de estado por defecto. Significa que todo ha salido bien.
* 301: El documento solicitado ha cambiado de ubicación, si se ha indicado la nueva ruta, se redirigirá de forma automática.
* 302: Igual que el 301 pero el cambio de ubicación es de manera temporal, también se te redirige de manera automática.
* 401: No se dispone de autorización para ver el contenido.
* 404: El contenido solicitado no se ha encontrado.
* 500: Error del servidor web