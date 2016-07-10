# Configuration.

Tempest includes an inbuilt method for managing configuration across different environments. This happens via the [`Configuration`](http://reference.tempest.martywallace.com/classes/Tempest.Configuration.html) class.

## Providing Configuration.

When [instantiating Tempest](http://reference.tempest.martywallace.com/classes/Tempest.Tempest.html#method_instantiate), you are able to provide a path to a configuration file that it will load and make use of. The configuration file is simply a `.php` file that returns an array containing your configuration options:

```
return array(
    'myConfigVar' => 'Hello World!'
);
```

Variables set in your configuration are accessible via your main application instance:

```
App::get()->config->get('myConfigVar'); // Hello World!
```

## Environments.

You are able to break your configuration down by environment. The environment is defined by an environment variable on your server named `PHP_ENV`. Tempest assumes you will make use of three environments that it provides constants for in the [`Environment` class](http://reference.tempest.martywallace.com/classes/Tempest.Environment.html): `dev`, `stage` and `prod`.

To enable multi-environment configuration, your array must have a key `*` defined. This key stores the default configuration that applies to all environments. `Environment` provides a constant [`ALL`](http://reference.tempest.martywallace.com/classes/Tempest.Environment.html#constant_ALL) if you'd prefer to use that for clarity:

```
use Tempest\Environment;

return array(
    Environment::ALL => array(
        'myConfigVar' => 'Hello World!'
    ),

    Environment::DEV => array(
        'myConfigVar' => 'Hello Dev!'
    )
);
```

> Note: The default environment if one is not set on the server is `dev`.

## Inbuilt Options.

There are a handful of inbuild configuration options too:


<table>
	<thead>
		<tr>
			<th>Option</th>
			<th>Type</th>
			<th>Default</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th colspan="4">Core</th>
		</tr>
		<tr>
			<td><code>enabled</code></td>
			<td><code>bool</code></td>
			<td><code>true</code></td>
			<td>Whether or not the site is enabled. If not, the site does not activate any services or trigger any routes. A 503 Service Unavailable response is sent while the site is not enabled.</td>
		</tr>
		<tr>
			<td><code>url</code></td>
			<td><code>string</code></td>
			<td>Educated guess using server name and port variables.</td>
			<td>The application URL e.g. <code>http://yoursite.com</code>.</td>
		</tr>
		<tr>
			<td><code>timezone</code></td>
			<td><code>string</code></td>
			<td>Default timezone provided by your PHP installation.</td>
			<td>The application timezone.</td>
		</tr>
		<tr>
			<th colspan="4">Routing</th>
		</tr>
		<tr>
			<td><code>routes</code></td>
			<td><code>array[]</code></td>
			<td><code>array()</code></td>
			<td>
				An array containing route information. Valid route information can be in any of these formats:
				<ul>
					<li><code>[uri, controller]</code></li>
					<li><code>[uri, method, controller]</code></li>
					<li><code>[uri, method, ...middleware, controller]</code></li>
				</ul>
				Where <code>method</code> is the HTTP method e.g. <code>GET</code> or <code>POST</code>. Middleware is executed in the order they are defined.
			</td>
		</tr>
		<tr>
			<th colspan="4">Connections</th>
		</tr>
		<tr>
			<td><code>db</code></td>
			<td><code>string</code></td>
			<td>-</td>
			<td>If defined, provides the connection details used by the internal database service. The value expected in a string in the following format: <code>mysql://user:password@host/database</code>.</td>
		</tr>
		<tr>
			<th colspan="4">Paths</th>
		</tr>
		<tr>
			<td><code>templates</code></td>
			<td><code>string|string[]</code></td>
			<td>---</td>
			<td>A path or array of paths where application level Twig templates can be loaded from.</td>
		</tr>
		<tr>
			<td><code>controllers</code></td>
			<td><code>string</code></td>
			<td><code>Controllers</code></td>
			<td>The base namespace for all controller classes.</td>
		</tr>
		<tr>
			<td><code>middleware</code></td>
			<td><code>string</code></td>
			<td><code>Middleware</code></td>
			<td>The base namespace for all middleware classes.</td>
		</tr>
	</tbody>
</table>