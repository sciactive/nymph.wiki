# App Template Setup

You can use the app template to set up Nymph and Nymph PubSub for you. All you need to install is Docker.

[Nymph App Template](https://github.com/hperrin/nymph-template)

# Manual Setup

You can manually set up Nymph if you don't want to use the app template. You need to install a DB (MySQL/PostgreSQL/SQLite3), an HTTP server (eg. Apache or nginx), PHP, Composer, and NPM.

### Database Setup

If you're using SQLite3, you don't need to create anything. Nymph will create a SQLite3 database in whatever file you put in your config.

If you're using MySQL or PostgreSQL, before you can set up Nymph, you must create a database for it. Make sure that your database is accessible from the hosts that will run Nymph. You don't need to create any tables in the database; Nymph will do that for you.

### Configuration

Create a new `config.php` file and put something like this in it:

```php
// Nymph's configuration.

\Nymph\Nymph::configure([
  'MySQL' => [
    'host' => 'mysqlhost.yourdomain.com',
    'post' => 3306,
    'database' => 'yourdatabase',
    'user' => 'youruser',
    'password' => 'yourpassword'
  ]
]);
```

By default, Nymph will use the MySQL driver. If you're using PostgreSQL instead, you must set driver to 'PostgreSQL':

```php
\Nymph\Nymph::configure([
  'driver' => 'PostgreSQL',
  'PostgreSQL' => [
    'host' => 'pgsqlhost.yourdomain.com',
    'port' => 5432,
    'database' => 'yourdatabase',
    'user' => 'youruser',
    'password' => 'yourpassword'
  ]
]);
```

And for SQLite3:

```php
\Nymph\Nymph::configure([
  'driver' => 'SQLite3',
  'SQLite3' => [
    'filename' => '/path/to/mydatabase.sqlite'
  ]
]);
```

You can look in the [`conf/defaults.php` file in the `nymph-server` repo](https://github.com/sciactive/nymph-server/blob/master/conf/defaults.php) to see the other configuration options.

If you're using PostgreSQL, your PCRE queries (the "match" clause) will be greatly improved if you can install the [PL/Perl Procedural Language](http://www.postgresql.org/docs/9.1/static/plperl.html). If you can install it, you can turn the feature on, by setting the 'use_plperl' option to `true`.

Now you can start writing the PHP file that will load Nymph.

## Loading Nymph in PHP

### Requirements

Composer will download all the necessary requirements, and you can use the `vendor/autoload.php` file it creates to include everything you need.

### Loading the Nymph Object

Load your configuration file.

```php
require 'config.php';
```

When using Nymph, you will surely be writing your own classes to extend `Entity`. You will need to load these classes before you can start using them. In this example, we'll include the ones from the examples in the repository. It will also be easier to use `Nymph` instead of `\Nymph\Nymph` with a `use` statement.

```php
use Nymph\Nymph as Nymph;
require 'nymph/examples/employee/Employee.php';
require 'nymph/examples/todo/Todo.php';
```

Now, you can begin using Nymph in PHP.

```php
// Create an entity.
$newEntity = new Employee();
$newEntity->name = 'John Doe';
$newEntity->title = 'Senior Person';
$newEntity->salary = 5000000;
$newEntity->start_date = time();
$newEntity->save();

// Retrieve an entity.
$entity = Nymph::getEntity(['class' => Employee], ['&', 'strict' => ['name', 'John Doe']]);
```

### Setting Up a Nymph REST Endpoint

Once you've loaded Nymph, you can set up a REST endpoint for the Nymph Client. You do this using the REST class. You can see an example of a Nymph REST endpoint in the [rest.php example file](https://github.com/sciactive/nymph-examples/blob/master/examples/rest.php).

```php
$NymphREST = new \Nymph\REST();

if (in_array($_SERVER['REQUEST_METHOD'], ['PUT', 'PATCH', 'DELETE'])) {
  parse_str(file_get_contents("php://input"), $args);
  $NymphREST->run($_SERVER['REQUEST_METHOD'], $args['action'], $args['data']);
} else {
  $NymphREST->run($_SERVER['REQUEST_METHOD'], $_REQUEST['action'], $_REQUEST['data']);
}
```

Now you are ready to load Nymph in your JavaScript.

## Loading Nymph in JavaScript

### Requirements

Nymph requires Promises. Promises may already be supported in your target browsers, but if they aren't, you can use a polyfill.

### Loading the Nymph Object

Your configuration can be assigned to a global variable named `NymphOptions` before Nymph is loaded, or provided to Nymph later with `init`.

```html
<script>
  // Providing your options as a global.
  NymphOptions = {
    restURL: 'path/to/your/rest/endpoint',
    pubsubURL: 'wss://websockethost.yourdomain.com',
    rateLimit: 100
  };
</script>
```

```js
// Providing your options directly to Nymph.
import {Nymph, PubSub} from 'nymph-client';

let NymphOptions = {
  restURL: 'path/to/your/rest/endpoint',
  pubsubURL: 'wss://websockethost.yourdomain.com',
  rateLimit: 100
};

Nymph.init(NymphOptions);
PubSub.init(NymphOptions);
```

If you're not using a bundler, include the client files.

```html
<script src="node-modules/nymph-client/lib/Nymph.js"></script>
<script src="node-modules/nymph-client/lib/Entity.js"></script>
<script src="node-modules/nymph-client/lib/PubSub.js"></script>
<script src="node-modules/nymph-client/lib/NymphClient.js"></script>
<!-- And include all your custom classes. Again, we'll include the ones from the examples repo here. -->
<script src="vendor/sciactive/nymph-examples/examples/employee/Employee.js"></script>
<script src="vendor/sciactive/nymph-examples/examples/todo/Todo.js"></script>
```

Now, you can begin using Nymph in JavaScript.

```js
import {Nymph} from 'nymph-client';
import Employee from 'Employee';

// Create an entity.
let entity = new Employee();
entity.set({
  'name': 'John Doe',
  'title': 'Senior Person',
  'salary': 5000000,
  'start_date': (new Date().getTime()) / 1000
});
entity.save().then(() => {
  alert("Yay, it worked. Here's John: \n"+JSON.stringify(entity));
}, errObj => {
  alert("Uh oh, it didn't work. Here's the error: \n"+errObj.textStatus);
});

// Retrieve an entity.
Nymph.getEntity({'class': Employee.class}, {'type': '&', 'strict': ['name', 'John Doe']}).then(entity => {
  alert("Here's an employee: \n"+JSON.stringify(entity));
}, errObj => {
  alert("Uh oh, it didn't work. Here's the error: \n"+errObj.textStatus);
});
```

**:grinning: Congratulations! You've set up a Nymph server and client!**

Now go build an amazing app!