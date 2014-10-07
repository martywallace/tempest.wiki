# Helpers

## Database

There is a small class provided to assist with basic interactions with a MySQL database, `Tempest\MySQL\Database`.

### Fetching a single value.

You can fetch a single value (e.g. `COUNT(*)`) using the `prop` method:

<pre>
$count = $db->prop("SELECT COUNT(*) FROM table");
</pre>

## Miscellaneous