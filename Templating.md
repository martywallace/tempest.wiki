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