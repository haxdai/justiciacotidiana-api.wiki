La aplicación justiciacotidiana implementa un API REST para el consumo, por parte de aplicaciones móviles, de los datos del portal de Justicia Cotidiana.

Esta API acepta y devuelve contenido JSON (application/json) y hace uso de los métodos HTTP GET, POST, PUT y DELETE de la siguiente manera:

###Método GET
Obtiene la representación JSON de un recurso o un conjunto de recursos.

####Obtener la lista de recursos
Para obtener, por ejemplo, la lista de testimonios:

````bash
curl http://localhost/api/v1/testimonios
````

#####Respuesta satisfactoria
La respuesta de la petición contendrá en el encabezado el estatus 200 (OK) y el cuerpo de la respuesta será un JSON con la lista de recursos encontrados, conforme al siguiente formato:

````json
{
    "count": 1,
    "items": [
        {
            "_id": "54a5a8a7e4b0cb0bb7d90769",
            "name": "",
            "email": "mail@gmail.com",
            "category": "Justicia para familias",
            "explanation": "Tengo un problema legal",
            "entidadFederativa": "19",
            "gender": "Hombre",
            "age": "18-21",
            "grade": "Maestro",
            "created": "2015-01-01T20:05:59Z"
        }
    ]
}
````

El formato usado para fechas es el estándar ISO8601.

#####Respuesta errónea
El método GET es el único permitido para la raíz de los recursos, por lo que cualquier intento de ejecución de otro método HTTP devolverá en el encabezado de la respuesta el código de estatus 405 (Método no permitido).

####Obtener un recurso específico
Para obtener un recurso específico, deberá agregar el ID del mismo a la petición:
````bash
curl http://localhost/api/v1/testimonios/54a5a8a7e4b0cb0bb7d90769
````

#####Respuesta satisfactoria
La respuesta de la petición contendrá en el encabezado el estatus 200 (OK) y el cuerpo de la respuesta será un JSON con la información del recurso encontrado, conforme al siguiente formato:
````json
{
    "_id": "54a5a8a7e4b0cb0bb7d90769",
    "name": "",
    "email": "mail@gmail.com",
    "category": "Justicia para familias",
    "explanation": "Tengo un problema legal",
    "entidadFederativa": "19",
    "gender": "Hombre",
    "age": "18-21",
    "grade": "Maestro",
    "created": "2015-01-01T20:05:59Z"
}
````
#####Respuesta errónea
En caso de que el recurso solicitado no exista, el servidor devolverá en el encabezado de la respuesta el código de estatus 404 (Not found). Por otro lado, si existe algún problema interno al generar la respuesta, el servidor devolverá en el encabezado el código de estatus 500 (Error interno del servidor). 