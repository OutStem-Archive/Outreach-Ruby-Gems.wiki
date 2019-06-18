# Restful Client Ruby Object
## Class Methods (class RestClient)

### initialize(uri, headers, rest_type, ssl, params)
Initialize the object to perform the operations.

Params:
 + uri (String): The URL to perform the request against
 + headers (Hash): Object that resembles the following structure:
   ```
   {
     'Content-Type' => 'application/json'   
   }
   ```
 + rest_type (resttype): Module that defines the type of operation that we are about to perform
 + ssl (boolean): True to enable ssl; false to disable ssl
 + params (Hash): An object that represents the query string parameters to assign to the URL within
   the given restful invocation: `{'state' => 'started'}

### getURI()
Returns the URI (String) of the web request.

### getHost()
Returns the URL's HOST (String).

### getPort()
Returns the URL's PORT (String).

### getPath()
Returns the URL's PATH (String).

### getQuery()
Returns the URL's query string params (String).

### setQueryStringParams(params)
Sets the URL's Query string params.

Params:
 + params (Hash): The params for the URL.

### setBody(content)
Sets the URL's body.

Params:
 + content (Hash): The body of the web request
   Ex:
   ```
   {
     "action":"coreui_Repository",
     "method":"update"
   }.to_json
   ```

### getBody()
Returns (Hash) JSON body of the web request

### post()
Performs the HTTP POST request and returns (HTTPResponse) object containing all of the response information.

### get()
Performs the HTTP GET request and returns (HTTPResponse) object containing all of the response information.

