Basic *logicless* templating is provided. Though not as featureful as most templating languages, it provides all the tools you need for fast, easy insertion of data into your front-end markup. If an alternate templating language like Twig is preferred, the templating that Tempest provides is completely decoupled from the rest of the framework.

### Using alternatives

To use an alternative templating library, simply use the `Tempest\Output\HTMLOutput` class, providing the result of whatever templating logic you have used as the `$content` value, e.g.

<pre>
public function home(Request $request)
{
    $loader = new Twig_Loader_String();
    $twig = new Twig_Environment($loader);

    return new HTMLOutput(
        $twig->render("Hello {{ name }}!", ["name" => "Marty"])
    );
}
</pre>

### The markup

The provided templating markup is pretty typical, for example:

<pre>
{{ value }}                    - A value.
{{ func() }}                   - The result of a function call.
{{ item.prop }}                - A nested value of an array or object.
{{ item.func() }}              - The result of a function called on an object.
{{ @context.prop }}            - A value allocated to a given context.
{{ @context.func() }}          - The result of a function called in a given
                                 context.
{{ item.nested.func().prop }}  - A value on an array object returned by
                                 a nested function.
{{ value : hook }}             - A value altered by a hook.
{{ func() : hookA : hookB }}   - The result of a function altered by hookA,
                                 then by hookB.
</pre>

The `~/` phrase is also provided. It allows you to reference the application root from your templates. For example, external JavaScript may be added to the page via:

<pre>
&lt;script src="~/client/js/script.js"&gt;&lt;/script&gt;
</pre>

### Loading &amp; creating

Templates can be created via either of the following two methods:

<pre>
$template = new Template('Some {{ content }}.'); // or
$template = Template::create('Some {{ content }}.');
</pre>

Both methods produce the same result; the latter is a convenience method provided to clean up single-line create-and-bind actions like the below:

<pre>
$template = Template::create('Hi {{ name }}!')->bind(["name" => "Marty"]);
</pre>

Template content can be stored as files within your application and loaded via the static `load()` method. This is the recommended way to work with templates, as it keeps HTML out of your PHP scripts, making markup easier to locate and greatly improving workflow in a team made up of separate back-end and front-end developers. Example usage:

<pre>
$template = Template::load("my-template.html");
</pre>

The provided path is relative to `client/templates/` by default, but can be changed in the `config.php`. Once a template has been loaded, its contents are stored in memory, meaning subsequent `load()` calls on the same file will not re-load the target file.

### Binding data

Data is bound to a template using the `bind()` method. A simple example to provide a value for `{{ value }}` would be:

<pre>
$template = Template::create("Hello {{ value }}!");
$template->bind(["value" => "Marty"]);
</pre>

Binding can be locked to tokens that begin with a context name, defined by `{{ @contextName.thing }}`. To use contextual data binding, provide a context name as the 2nd argument of `bind()`:

<pre>
$template = Template::create("Hello {{ @marty.name }} & {{ @daniel.name }}.");
$template->bind(["name" => "Marty"], "marty");
$template->bind(["name" => "Daniel"], "daniel");
</pre>

### Chaining

Many of the Template methods are chainable, allowing you write the above sample like so:

<pre>
$template->bind(["name" => "Marty"], "marty")
    ->bind(["name" => "Daniel"], "daniel");
</pre>

### Batching

Batching allows you to take an array of elements and bind each one to a copy of a template, then return the merged copies as a whole. For example, given then template:

<pre>
&lt;li&gt;{{ first }} {{ last }}&lt;/li&gt;
</pre>

We can provide an array of multiple nested arrays with the keys `first` and `last` using the `batch()` method:

<pre>
$batch = $template->batch([
    ["first" => "Marty", "last" => "Wallace"],
    ["first" => "John", "last" => "Smith"],
    ["first" => "Jane", "last" => "Citizen"]
]);
</pre>

Which assigns to `$batch` a new template with the following content:

<pre>
&lt;li&gt;Marty Wallace&lt;/li&gt;
&lt;li&gt;John Smith&lt;/li&gt;
&lt;li&gt;Jane Citizen&lt;/li&gt;
</pre>

The 2nd argument of `batch()` allows you to define an alternate template to use if the collection provided was empty:

<pre>
$batch = $template->batch([], Template::create("&lt;li&gt;No results.&lt;/li&gt;"));
</pre>

If the 2nd argument is omitted and the collection is empty, the result template will be empty.

Batching also works with an array of key => value pairs using the `{{ key }}` and `{{ value }}` tokens in your template:

<pre>
$template = Template::create('&lt;option value="{{ key }}"&gt;{{ value }}&lt;/option&gt;');
$batch = $template->batch([
    "some-value" => "Some Value",
    "another-value" => "Another Value"
]);
</pre>

### Hooks

Hooks allow bound data to be manipulated via the template markup. Hooks are added to a template token using `: hook` syntax, e.g.

<pre>
{{ id : sha1 }}
</pre>

This will call a static method named `sha1` on `Tempest\Templating\Hooks`. The value of `id` is passed to this method, and the final value inserted into the template will be its return value.

You are able to call unlimited hooks by appending more `: hook` statements, e.g.

<pre>
{{ email : lcase : sha1 }}
</pre>

The hooks are applied to the value in the order they are defined. This means that the above line will convert the value of `email` to lower-case *first*, then hash that lower-case value using the SHA1 algorithm.

### Markers

There are a small handful of 'markers' that can prefix a token. These markers provide some common behaviour without the need of overly verbose hooks. Any number of markers may be added to a token, the syntax being:

<pre>
{{ ?value }}
{{ *!func() }}
</pre>

The current available markers are:

* `?` - If the final value is `null`, replace the token with an empty string instead of the text `"null"`.
* `!` - Escape the final value. This is the same as using `htmlspecialchars` on the value and is essential when displaying user input in a template (e.g. if you have a `user-comment.html` template).
* `*` - If the token did not have a value bound to it, replace it with an empty string.