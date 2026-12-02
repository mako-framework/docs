# Databases

--------------------------------------------------------

* [Connections](#connections)
	- [Basics](#connections:basics)
	- [Connection status](#connections:connection_status)
	- [Magic shortcut](#connections:magic_shortcut)
* [Querying](#querying)
	- [Basics](#querying:basics)
	- [Fetching data](#querying:fetching_data)
* [Parameter types](#parameter_types)
	- [Sensitive strings](#parameter_types:sensitive_strings)
	- [Large objects](#parameter_types:large_objects)
* [Transactions](#transactions)
	- [Basics](#transactions:basics)
	- [Savepoints](#transactions:savepoints)
* [Query builder](#query_builder)
* [Accessing the underlying PDO instance](#accessing_the_underlying_pdo_instance)

--------------------------------------------------------

The database connection manager provides a simple way of handling database connections in your application.

--------------------------------------------------------

### <a id="connections" href="#connections">Connections</a>

#### <a id="connections:basics" href="#connections:basics">Basics</a>

Creating a database connection is done using the `ConnectionManager::getConnection()` method.

```php
// Returns connection object using the "default" database configuration defined in the config file

$connection = $this->database->getConnection();

// Returns connection object using the "mydb" database configuration defined in the config file

$connection = $this->database->getConnection('mydb');
```

#### <a id="connections:connection_status" href="#connections:connection_status">Connection status</a>

You can check if a connection is still alive using the `Connection::isAlive()` method. It will return `true` if it is and `false` if not.

```php
$isConnectionAlive = $connection->isAlive();
```

You can attempt to reconnect using the `Connection::reconnect()` method.

```php
$connection->reconnect();
```

> You can configure the connection to automatically reconnect in the `app/config/database.php` configuration file. Note that Mako will not attempt to automatically reconnect if the connection was lost during a transaction.

#### <a id="connections:magic_shortcut" href="#connections:magic_shortcut">Magic shortcut</a>

You can access the default database connection directly without having to go through the `getConnection` method thanks to the magic `__call` method.

```php
$this->database->query('INSERT INTO `foo` (`bar`, `baz`) VALUES (?, ?)', ['fruit', 'banana']);
```

--------------------------------------------------------

### <a id="querying" href="#querying">Querying</a>

#### <a id="querying:basics" href="#querying:basics">Basics</a>

The `Connection::query()` method lets you execute a query. It returns `true` on success and `false` on failure.

```php
$connection->query('INSERT INTO `foo` (`bar`, `baz`) VALUES (?, ?)', ['fruit', 'banana']);
```

The `Connection::queryAndCount()` method will return the number of rows modified by the query.

```php
$count = $connection->queryAndCount('UPDATE `users` SET `email` = ?', ['foo@example.org']);

$count = $connection->queryAndCount('DELETE FROM `users`');
```

#### <a id="querying:fetching_data" href="#querying:fetching_data">Fetching data</a>

The `Connection::first()` method executes a query and returns the first row of the result set or `null` if nothing is found.

```php
$row = $connection->first('SELECT * FROM `foo` WHERE `bar` = ?', [$bar]);
```

The `Connection::firstOrThrow()` method executes a query and returns the first row of the result set or throws an exception if nothing is found.

```php
// By default if throws a mako\database\exceptions\NotFoundException

$row = $connection->firstOrThrow('SELECT * FROM `foo` WHERE `bar` = ?', [$bar]);

// But you can make it throw any exception you want 
// You can for example throw a mako\http\exceptions\NotFoundException to display a 404 page

$row = $connection->firstOrThrow('SELECT * FROM `foo` WHERE `bar` = ?', [$bar], NotFoundException::class);
```

The `Connection::all()` method executes a query and returns an array containing all of the result set rows.

```php
$rows = $connection->all('SELECT * FROM `foo` WHERE `bar` = ?', [$bar]);

// There's also a handy syntax for assigning arrays for use in "IN" clauses

$rows = $connection->all('SELECT * FROM `foo` WHERE `bar` IN ([?])', [['banana', 'apple']]);
```

The `Connection::yield()` method executes a query and returns a generator that lets you iterate over the result set rows. This is very useful if you want to process a large dataset without having to worry about memory consumption.

```php
$rows = $connection->yield('SELECT * FROM `foo` WHERE `bar` = ?', [$bar]);
```

> Note: When using MySQL you might have to configure PDO to use [unbuffered queries](https://php.net/manual/en/mysqlinfo.concepts.buffering.php) for this to work as expected.
{.warning}

The `Connection::column()` method executes a query and returns the value of the first column of the first row of the result set or `null` if nothing is found.

```php
$email = $connection->column('SELECT `email` FROM `users` WHERE `id` = ?', [1]);
```

The `Connection::columns()` method executes a query and returns an array containing the values of the first column.

```php
$emails = $connection->columns('SELECT `email` FROM `users`');
```

The `Connection::pairs()` method will return an array where the first column is used as array keys and the second column is used as array values.

```php
$pairs = $connection->pairs('SELECT `id`, `email` FROM `users`');
```

The `blob` method allows you to stream the contents of a blob column. The method will return `null` if no matching record is found.

```php
$stream = $connection->blob('SELECT `image` FROM `images` WHERE `id` = ?', [1]);

if ($stream !== null) {
	$image = fopen('image.jpg');

	stream_copy_to_stream($stream, $image);

	fclose($image);

	fclose($stream);
}
```

--------------------------------------------------------

### <a id="parameter_types" href="#parameter_types">Parameter types</a>

Mako provides special types that can be used when binding parameters to a query.

#### <a id="parameter_types:sensitive_strings" href="#parameter_types:sensitive_strings">Sensitive strings</a>

You can use the `SensitiveString` type when binding a value that should not appear in Mako's query log or in the query included in a database exception.

```php
use mako\database\types\SensitiveString;

$connection->query(
	'INSERT INTO `api_credentials` (`user_id`, `token`) VALUES (?, ?)',
	[$userId, new SensitiveString($token)]
);
```

The value is sent to the database as a string, but the query log and the query included in a database exception will contain the type's class name instead of the value. You can also pass `null`, which will be bound as SQL `NULL`.

Sensitive strings can also be used with the query builder:

```php
$credential = $connection->getQuery()
->table('api_credentials')
->where('token', '=', new SensitiveString($token))
->first();
```

> `SensitiveString` does not encrypt or hash the value. It only keeps the value out of Mako's query log and the query included in a database exception.
{.warning}

#### <a id="parameter_types:large_objects" href="#parameter_types:large_objects">Large objects</a>

You can use the `LargeObject` type to bind a value as a PDO large object. This is useful when storing binary data from a stream.

```php
use mako\database\types\LargeObject;

$stream = fopen('image.jpg', 'rb');

$connection->query(
	'INSERT INTO `images` (`image`) VALUES (?)',
	[new LargeObject($stream)]
);

fclose($stream);
```

See the `Connection::blob()` method above for an example of reading a blob column as a stream.

--------------------------------------------------------

### <a id="transactions" href="#transactions">Transactions</a>

#### <a id="transactions:basics" href="#transactions:basics">Basics</a>

> Transactions only work if the storage engine you're using supports them.

You begin a transaction using the `Connection::beginTransaction()` method.

```php
$connection->beginTransaction();
```

Committing the transaction is done using the `Connection::commitTransaction()` method.

```php
$connection->commitTransaction();
```

Rolling back the transaction is done using the `Connection::rollBackTransaction()` method.

```php
$connection->rollBackTransaction();
```

You can check whether or not you're already in a transaction using the `Connection::inTransaction()` method.

```php
$inTransaction = $connection->inTransaction();
```

The `Connection::transaction()` method provides a handy shortcut for performing simple database transactions. Any failed queries in the closure will automatically roll back the transaction.

```php
$connection->transaction(function ($connection) {
	$connection->getQuery()->table('accounts')->where('user_id', '=', 10)->decrement('cash', 100);

	$connection->getQuery()->table('accounts')->where('user_id', '=', 20)->increment('cash', 100);
});
```

#### <a id="transactions:savepoints" href="#transactions:savepoints">Savepoints</a>

Nested transactions are also supported using savepoints.

In the example below we'll create a user named `foo`. The nested transaction that would have created a second user named `bar` will fail since the table name is misspelled.

The parent transaction is unaffected and `foo` user is still created. If you want your entire transaction to roll back when the nested transaction fails then you can just re-throw the exception.

```php
try
{
	$connection->beginTransaction();

	$connection->getQuery()->table('users')->insert(['username' => 'foo']);

	{
		$connection->beginTransaction();

		try
		{
			$connection->getQuery()->table('usesr')->insert(['username' => 'bar']);

			$connection->commitTransaction();
		}
		catch(PDOException $e)
		{
				$connection->rollbackTransaction();

				// throw $e; // Re-throw the exception to roll back the parent transaction as well
		}
	}

	$connection->commitTransaction();
}
catch(PDOException $e)
{
		$connection->rollbackTransaction();
}
```

You can get the transaction nesting level at any point using the `Connection::getTransactionNestingLevel()` method.

```php
$nestingLevel = $connection->getTransactionNestingLevel();
```

Transaction nesting is also possible when using the `Connection::transaction()` method but keep in mind that the entire transaction will be rolled back if any of the nested transactions fail.

--------------------------------------------------------

### <a id="query_builder" href="#query_builder">Query builder</a>

The `Connection::getQuery()` method returns an instance of the [query builder](:base_url:/docs/:version:/databases-sql:query-builder) which allows you to build database agnostic queries programmatically.

```php
$rows = $connection->getQuery()->table('foo')->where('bar', '=', $bar)->all();
```

--------------------------------------------------------

### <a id="accessing_the_underlying_pdo_instance" href="#accessing_the_underlying_pdo_instance">Accessing the underlying PDO instance</a>

You can also access the [PDO](https://php.net/manual/en/book.pdo.php) object directly when needed.

```php
$serverVersion = $connection->getPDO()->getAttribute(PDO::ATTR_SERVER_VERSION);
```
