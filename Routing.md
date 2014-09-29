Routing maps client requests to actions and responses defined by the application. In its simplest form, the router is responsible for taking the request URI and responding to the client with HTML content associated with that URI.

In a typical scenario, routes are defined in the site configuration. Each item in the routes array follows the following format:

<pre>
"/uri" => "ResponseClass::responseMethod"
   ^             ^               ^
   |             |               |
   |             |               +----- An optional method within the
   |             |                      response class. If this is not provided,
   |             |                      the application will attempt to find and
   |             |                      call a method named 'index'.
   |             +----- The class that will handle the request.
   +----- The input URI to handle.
</pre>

The input URI is *relative to the application root*. This means that your application is portable across directories on your web-server without the need to reconfigure.