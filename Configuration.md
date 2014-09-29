# Configuration

Tempest manages site configuration via a <code>config.php</code> file located in the app root. The configuration should contain data that may need to be changed easily across the application, routes, database connection details, etc.

By default, the site configuration allows you to define the [routes](Routing) used by the application, paths to files and directories used by the application, the title and the timezone.

Configuration data can be accessed anywhere in your application via the <code>Tempest\Base\Config</code> class. For example, the <code>title</code> could be accessed like so:

<pre>
use Tempest\Base\Config;

echo Config::data("title");
</pre>

Dot notation can be used to access nested configuration data. For example, we might have the following in the <code>config.php</code>:

<pre>
return array(
    "service" => array(
        "endpoint" => "http://service.com/api/",
        "token" => "abcde"
    )
);
</pre>

In this case, we can access the value of the service endpoint like so:

<pre>
$endpoint = Config::data("service.endpoint");
</pre>

When dealing with potentially unset configuration data, a default value may be passed to the <code>data()</code> method. The default value is <code>null</code> if one was not provided. Example:

<pre>
echo Config::data("timezone", "Australia/Sydney");
</pre>