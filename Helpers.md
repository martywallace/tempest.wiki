# Helpers

## Database

There is a small class provided to assist with basic interactions with a MySQL database, `Tempest\MySQL\Database`.

### Fetching a single value

You can fetch a single value (e.g. `COUNT(*)`) using the `prop` method:

<pre>
$count = $db->prop("SELECT COUNT(*) FROM table");
</pre>

### Fetching a collection

You can fetch a collection of results optionally mapped to class instances using the `all` method:

<pre>
$people = $db->all("SELECT first, last FROM people");
</pre>

### Fetching the first result only

You can use the `first` method in the same manner as the `all` method. It will return the first object.

<pre>
$person = $db->first("SELECT first, last FROM people LIMIT 1");
</pre>

### Inserting data

A helper for inserting data into a table is provided via the `insert`:

<pre>
$db->insert('people', [
    'first' => "Marty",
    'last' => "Wallace"
]);
</pre>