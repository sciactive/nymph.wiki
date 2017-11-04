# App Template Setup (The easy way)

You can use the app template to set up Nymph and Nymph PubSub for you. All you need to install is Docker.

[Nymph App Template](https://github.com/hperrin/nymph-template)

# Manual Setup (The hard way)

You can manually set up Nymph if you don't want to use the app template. You need to install MySQL/PostgreSQL, PHP, an HTTP server (eg. Apache or nginx), Composer, and Node.js.

### Database Setup

Before you can set up Nymph, you must create a database for it. You can use either MySQL or PostgreSQL. Make sure that your database is accessible from the server which will be running Nymph. You don't need to create any tables in the database; Nymph will do that for you.

### Configuration

Create a new `config.php` file and put something like this in it:

```php
// Nymph's configuration.

\Nymph\Nymph::configure([
  'MySQL' => [
    'host' => '127.0.0.1',
    'database' => 'yourdatabase',
    'user' => 'youruser',
    'password' => 'yourpassword'
  ]
]);
```

By default, Nymph will use the MySQL driver. If you're using MySQL, you can edit the values already there. If you're using PostgreSQL instead, you must use the following lines:

```php
\Nymph\Nymph::configure([
  'driver' => 'PostgreSQL',
  'PostgreSQL' => [
    'host' => '127.0.0.1',
    'database' => 'yourdatabase',
    'user' => 'youruser',
    'password' => 'yourpassword'
  ]
]);
```

You can look in the `conf/defaults.php` file in the `nymph-server` repo to see the other configuration options. Editing them is easy, if you follow this translation guide:

```php
// A top level entry, like this:
return (object) [
  'cache' => [
    'cname' => 'Cache Entities',
    'description' => 'Cache recently retrieved entities to speed up database queries. Uses more memory.',
    'value' => false,
  ],
];
// Can be altered like this:
\Nymph\Nymph::configure([
  'cache' => true
]);

// A lower level entry, like this:
return (object) [
  'MySQL' => (object) [
    'host' => [
      'cname' => 'Host',
      'description' => 'The host on which to connect to MySQL.',
      'value' => 'localhost',
    ],
  ],
];
// Can be altered like this:
\Nymph\Nymph::configure([
  'MySQL' => [
    'host' => 'yourmysqlhost.domain',
  ]
]);
```

If you're using PostgreSQL, your PCRE RegExp queries (using the "match" criterion) will be greatly improved if you can install the [PL/Perl Procedural Language](http://www.postgresql.org/docs/9.1/static/plperl.html). If you can install it, you can turn the feature on, by setting the 'use_plperl' option to `true`.

Now you can start writing the PHP file that will load Nymph.

## Loading Nymph in PHP

### Requirements

If you are using Composer, it will download all the necessary requirements, and you can use the `vendor/autoload.php` file it creates to include everything you need.

Nymph uses [RequirePHP](https://github.com/sciactive/requirephp) for service location. So if you're not using Composer, you must include the `RequirePHP.php` file.

```php
require 'requirephp/src/RequirePHP.php';
```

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

Once you've loaded Nymph, you can set up a REST endpoint for the Nymph JavaScript object. You do this using the REST class. You can see an example of a Nymph REST endpoint in the [rest.php example file](https://github.com/sciactive/nymph-examples/blob/master/examples/rest.php).

```php
$NymphREST = new \Nymph\REST();

if (in_array($_SERVER['REQUEST_METHOD'], ['PUT', 'DELETE'])) {
  parse_str(file_get_contents("php://input"), $args);
  $NymphREST->run($_SERVER['REQUEST_METHOD'], $args['action'], $args['data']);
} else {
  $NymphREST->run($_SERVER['REQUEST_METHOD'], $_REQUEST['action'], $_REQUEST['data']);
}
```

Now you are ready to load Nymph in your JavaScript.

## Loading Nymph in JavaScript

### Requirements

Nymph requires JavaScript Promises. Promise objects may already be supported in your target browsers, but if they aren't, you can use the polyfill from promisejs.org to add support.

```html
<script type="text/javascript">
  (function(){
    var s = document.createElement("script"); s.setAttribute("src", "https://www.promisejs.org/polyfills/promise-5.0.0.min.js");
    (typeof Promise !== "undefined" && typeof Promise.all === "function") || document.getElementsByTagName('head')[0].appendChild(s);
  })();
</script>
```

### Loading the Nymph Object

Your configuration can be assigned to a global variable named `NymphOptions` before Nymph is loaded, or provided to Nymph later with `init`.

```html
<script>
  // Providing your options as a global.
  NymphOptions = {
    restURL: 'path/to/your/rest/endpoint',
    pubsubURL: 'ws://yourwebsockethost.domain:8080',
    rateLimit: 100
  };
</script>
```

```js
// Providing your options directly to Nymph.
import Nymph from "Nymph";
import PubSub from "NymphPubSub";

let NymphOptions = {
  restURL: 'path/to/your/rest/endpoint',
  pubsubURL: 'ws://yourwebsockethost.domain:8080',
  rateLimit: 100
};

Nymph.init(NymphOptions);
PubSub.init(NymphOptions);
```

Include the main Nymph JS file and the Entity JS file. You can also include the PubSub file to use PubSub features.

```html
<script src="node-modules/nymph-client/lib-umd/Nymph.js"></script>
<script src="node-modules/nymph-client/lib-umd/Entity.js"></script>
<script src="node-modules/nymph-client/lib-umd/PubSub.js"></script>
```

And lastly, include all your custom classes. These correspond to the ones you included in PHP. Again, in this example, we'll include the ones from the code examples.

```html
<script src="vendor/sciactive/nymph-examples/examples/employee/Employee.js"></script>
<script src="vendor/sciactive/nymph-examples/examples/todo/Todo.js"></script>
```

Now, you can begin using Nymph in JavaScript.

```js
import Nymph from "Nymph";
import Employee from "Employee";

// Create an entity.
let entity = new Employee();
entity.set({
  "name": "John Doe",
  "title": "Senior Person",
  "salary": 5000000,
  "start_date": (new Date().getTime()) / 1000
});
entity.save().then(john => {
  alert("Yay, it worked. Here's John: \n"+JSON.stringify(john));
}, errObj => {
  alert("Uh oh, it didn't work. Here's the error: \n"+errObj.textStatus);
});

// Retrieve an entity.
Nymph.getEntity({"class": Employee.class}, {"type": "&", "strict": ["name", "John Doe"]}).then(entity => {
  alert("Here's an employee: \n"+JSON.stringify(entity));
}, errObj => {
  alert("Uh oh, it didn't work. Here's the error: \n"+errObj.textStatus);
});
```

**:grinning: Congratulations! You've set up Nymph in both PHP and JavaScript!**

Now go build an amazing app!