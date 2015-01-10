###Método GET
Obtiene la representación JSON de un recurso o un conjunto de recursos.

####Obtener la lista de recursos
Para obtener, por ejemplo, la lista de testimonios:

````bash
curl -i http://localhost/api/v1/testimonios
````

#####Respuesta satisfactoria
La respuesta de la petición llevará en el encabezado el estatus 200 (OK): 

````bash
HTTP/1.1 200 OK
Server: Apache-Coyote/1.1
Content-Type: application/json
Content-Length: 281
Date: Fri, 02 Jan 2015 16:30:55 GMT
````

El cuerpo de la respuesta será un JSON con la lista de recursos encontrados, conforme al siguiente formato:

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
Los métodos GET y POST son los únicos permitidos para la raíz de los recursos, por lo que cualquier intento de ejecución de otro método HTTP devolverá en el encabezado de la respuesta el código de estatus 405 (Método no permitido):

````bash
HTTP/1.1 405 Method Not Allowed
Server: Apache-Coyote/1.1
Allow: POST,GET,OPTIONS
Content-Type: text/html;charset=utf-8
Content-Language: en
Content-Length: 1056
Date: Fri, 02 Jan 2015 16:33:56 GMT
````

####Obtener un recurso específico
Para obtener un recurso específico, deberá agregar el ID del mismo a la petición:
````bash
curl -i http://localhost/api/v1/testimonios/54a5a8a7e4b0cb0bb7d90769
````

#####Respuesta satisfactoria
La respuesta de la petición llevará en el encabezado el estatus 200 (OK): 

````bash
HTTP/1.1 200 OK
Server: Apache-Coyote/1.1
Content-Type: application/json
Content-Length: 281
Date: Fri, 02 Jan 2015 16:30:55 GMT
````

El cuerpo de la respuesta será un JSON con la información del recurso encontrado, conforme al siguiente formato:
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
En caso de que el recurso solicitado no exista, el servidor devolverá en el encabezado de la respuesta el código de estatus 404 (Not found).

````bash
HTTP/1.1 404 Not Found
Server: Apache-Coyote/1.1
Content-Type: text/html;charset=utf-8
Content-Language: en
Content-Length: 1010
Date: Fri, 02 Jan 2015 16:38:06 GMT
````

Por otro lado, los métodos aceptados para las peticiones hacia la URI de un elemento son GET, PUT y DELETE, por lo que cualquier intento de ejecución de otro método HTTP devolverá en el encabezado de la respuesta el código de estatus 405 (Método no permitido):

````bash
HTTP/1.1 405 Method Not Allowed
Server: Apache-Coyote/1.1
Allow: DELETE,GET,OPTIONS,PUT
Content-Type: text/html;charset=utf-8
Content-Language: en
Content-Length: 1056
Date: Fri, 02 Jan 2015 16:33:56 GMT
````

###Método POST
Crea un nuevo recurso en el servidor. Para la ejecución de este método, la petición deberá contener un encabezado **Content-Type** con valor **application/json**. El cuerpo de la petición deberá ser un JSON con la información del elemento a crear. Por ejemplo, para crear un nuevo testimonio en el servidor:

````bash
curl -i -X POST -H "Content-Type: application/json" -d '{"name": "","email": "mail@gmail.com","category": "Justicia para familias","explanation": "Tengo un problema legal","entidadFederativa": "19","gender": "Hombre","age": "18-21","grade": "Maestro"
}' http://localhost/api/v1/testimonios
````

Para crear un nuevo voto en el servidor:

````bash
curl -i -X POST -H "Content-Type: application/json" -d '{"proposalId":"54af05d31e6cb63c63fb4ff7", "fcbookid":"441952202605485","value":"contra"}' http://localhost/api/v1/votos
````

Para comentar una propuesta en el servidor:

````bash
curl -i -X POST -H "Content-Type: application/json" -d '{"parent":"","proposalId":"54af05d31e6cb63c63fb4ff7","from"{"fcbookid":"441952202605485","name":"Leonardo Sánchez"},"message":"Buena propuesta!"}' http://localhost/api/v1/comentarios
````

####Respuesta satisfactoria
La respuesta de la petición llevará en el encabezado el estatus 201 (Creado):

````bash
HTTP/1.1 201 Created
Server: Apache-Coyote/1.1
Content-Type: application/json
Content-Length: 15
Date: Fri, 02 Jan 2015 16:56:10 GMT
````

El cuerpo de la respuesta será un JSON con el ID del recurso creado, conforme al siguiente formato:

````json
{
    "result":"OK",
    "_id":"54a5a8a7e4b0cb0bb7d90769"
}
````

####Respuesta errónea
En caso de que el JSON enviado no se encuentre correctamente formateado, la respuesta de la petición llevará en el encabezado el código de error 400 (Petición incorrecta):

````bash
HTTP/1.1 400 Bad Request
Server: Apache-Coyote/1.1
Content-Type: application/json
Content-Length: 50
Date: Fri, 02 Jan 2015 20:08:34 GMT
Connection: close
````

El cuerpo de la respuesta será un JSON conforme al siguiente formato:

````json
{
    "message": "Unparseable content",
    "status": "ERROR"
}
````

Por otro lado, si la petición no cuenta con el encabezado **Content-Type** adecuado, la respuesta llevará en el encabezado el código de error 415 (Tipo de medio no soportado):

````bash
HTTP/1.1 415 Unsupported Media Type
Server: Apache-Coyote/1.1
Content-Type: text/html;charset=utf-8
Content-Length: 1117
Date: Fri, 02 Jan 2015 20:13:38 GMT
````

###Método PUT
Actualiza un recurso existente en el servidor. Para la ejecución de este método, la petición deberá contener un encabezado **Content-Type** con valor **application/json**. El cuerpo de la petición deberá ser un JSON con la nueva información del elemento. Por ejemplo, para actualizar un nuevo testimonio en el servidor:

````bash
curl -i -X PUT -H "Content-Type:application/json" -d '{"name": "","email": "mail@gmary": "Justicia para familias","explanation": "Tengo un problema legal2","entidadFederativa": "19","gender": "Hombre","age": "18-21","grade": "Maestro"}' http://localhost/api/v1/testimonios/54a5a8a7e4b0cb0bb7d90769
````

####Respuesta satisfactoria
La respuesta de la petición llevará en el encabezado el estatus 200 (OK):

````bash
HTTP/1.1 200 OK
Server: Apache-Coyote/1.1
Content-Type: application/json
Content-Length: 15
Date: Fri, 02 Jan 2015 21:26:16 GMT
````

El cuerpo de la respuesta será un JSON conforme al siguiente formato:

````json
{
    "result":"OK"
}
````

####Respuesta errónea
En caso de que el JSON enviado no se encuentre correctamente formateado, la respuesta de la petición llevará en el encabezado el código de error 400 (Petición incorrecta):

````bash
HTTP/1.1 400 Bad Request
Server: Apache-Coyote/1.1
Content-Type: application/json
Content-Length: 50
Date: Fri, 02 Jan 2015 20:08:34 GMT
Connection: close
````

El cuerpo de la respuesta será un JSON conforme al siguiente formato:

````json
{
    "message": "Unparseable content",
    "status": "ERROR"
}
````

Por otro lado, si la petición no cuenta con el encabezado **Content-Type** adecuado, la respuesta llevará en el encabezado el código de error 415 (Tipo de medio no soportado):

````bash
HTTP/1.1 415 Unsupported Media Type
Server: Apache-Coyote/1.1
Content-Type: text/html;charset=utf-8
Content-Length: 1117
Date: Fri, 02 Jan 2015 20:13:38 GMT
````

En caso de que el recurso a actualizar no exista, el servidor devolverá en el encabezado de la respuesta el código de estatus 404 (Not found).

````bash
HTTP/1.1 404 Not Found
Server: Apache-Coyote/1.1
Content-Type: text/html;charset=utf-8
Content-Language: en
Content-Length: 1010
Date: Fri, 02 Jan 2015 16:38:06 GMT
````

###Método DELETE
Elimina un recurso en el servidor, para ello deberá agregar el ID del elemento en la petición. Por ejemplo, para eliminar un testimonio:

````bash
curl -i -X DELETE http://localhost/api/v1/testimonios/54a5a8a7e4b0cb0bb7d90769
````

####Respuesta satisfactoria
La respuesta de la petición llevará en el encabezado el estatus 200 (OK):

````bash
HTTP/1.1 200 OK
Server: Apache-Coyote/1.1
Content-Type: application/json
Content-Length: 15
Date: Fri, 02 Jan 2015 21:26:16 GMT
````

####Respuesta errónea
En caso de que el recurso a eliminar no exista, el servidor devolverá en el encabezado de la respuesta el código de estatus 404 (Not found).

````bash
HTTP/1.1 404 Not Found
Server: Apache-Coyote/1.1
Content-Type: text/html;charset=utf-8
Content-Language: en
Content-Length: 1010
Date: Fri, 02 Jan 2015 16:38:06 GMT
````