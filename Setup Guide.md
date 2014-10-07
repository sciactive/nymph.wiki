## Database Setup

Before you can set up Nymph, you must create a database for it. You can use either MySQL or PostgreSQL. Make sure that your database is accessible from the server which will be running Nymph. You don't need to create any tables in the database, since Nymph will do that for you.

## Configuration

Locate the `examples/config.php` file, and copy it into the conf folder. This file should contain something similar to this:

```php
// Nymph's configuration.

$nymph_config = include(dirname(__FILE__).DIRECTORY_SEPARATOR.'../conf/defaults.php');

$nymph_config->MySQL->database['value'] = 'nymph_test';
$nymph_config->MySQL->user['value'] = 'nymph_test';
$nymph_config->MySQL->password['value'] = 'omgomg';

return $nymph_config;
```

> :information_source: Hint: You can create separate config files for production, development, and testing, and load the proper one with the same code depending on your environment.

By default, Nymph will use the MySQL driver. If you're using MySQL, you can edit the values already there. If you're using PostgreSQL instead, you must insert the following lines:

```php
$nymph_config->driver['value'] = 'PostgreSQL';
$nymph_config->PostgreSQL->database['value'] = 'yourdatabase';
$nymph_config->PostgreSQL->user['value'] = 'youruser';
$nymph_config->PostgreSQL->password['value'] = 'yourpassword';
```

You can look in the `conf/defaults.php` file to see the other configuration options. Editing them is easy, if you follow this translation guide:

```php
// A top level entry, like this:
return (object) array(
  'cache' => array(
    'cname' => 'Cache Entities',
    'description' => 'Cache recently retrieved entities to speed up database queries. Uses more memory.',
    'value' => false,
  ),
);
// Can be altered like this:
$nymph_config->cache['value'] = true;

// A lower level entry, like this:
return (object) array(
  'MySQL' => (object) array(
    'host' => array(
      'cname' => 'Host',
      'description' => 'The host on which to connect to MySQL.',
      'value' => 'localhost',
    ),
  ),
);
// Can be altered like this:
$nymph_config->MySQL->host['value'] = 'yourmysqlhost.domain';
```

If you're using PostgreSQL, your RegExp queries will be greatly improved if you can install the [PL/Perl Procedural Language](http://www.postgresql.org/docs/9.1/static/plperl.html). If you can't install it, you must turn the feature off to prevent errors, by adding this line:

```php
$nymph_config->use_plperl['value'] = false;
```

Now you can start writing the PHP file that will load Nymph.

# Loading Nymph in PHP

## Requirements

Nymph uses [RequirePHP](https://github.com/sciactive/requirephp) for service location. You don't have to use RequirePHP in your project, but you do have to create a container for Nymph to use. Include the `require.php` file, and instantiate your container.

```php
require("require.php");
$require = new RequirePHP();
```

> :information_source: Hint: You can create more than one Nymph instance by creating more RequirePHP containers.

## Loading the Nymph Object

Include the main Nymph file, and set up your configuration module in your RequirePHP container.

```php
require 'src/Nymph.php';
$require('NymphConfig', array(), function(){
  // Here is where you can select different configurations for production, dev, and testing.
  // We'll just keep it simple for this example and use the one you placed in conf/.
  return include 'conf/config.php';
});
```

If your RequirePHP container is named `$require`, Nymph will automatically load itself as the module "Nymph" in that container. If your container has another name, you must setup Nymph yourself with `setupNymph`.

```php
setupNymph($yourRequirePHPContainer);
```

When using Nymph, you will surely be writing your own classes to extend `Entity`. You will need to load these classes before you can start using them. In this example, we'll include the ones from the code examples. This **must** be done after loading Nymph for the first time, since that will load the `Entity` class for you to extend. There are two ways to do this:

```php
// This way must be done after you set up Nymph in your container.
$nymph = $require('Nymph');
require 'examples/classes/Employee.php';
require 'examples/classes/Todo.php';
```
or
```php
// This way can be done before you set up Nymph.
// RequirePHP will run it as soon as Nymph is available.
$require(array('Nymph'), function(){
	require 'examples/classes/Employee.php';
	require 'examples/classes/Todo.php';
});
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
$entity = $require('Nymph')->getEntity(
    array('class' => Employee),
    array('&',
      'tag' => array('employee')
    )
  );
```

## Setting Up a Nymph REST Endpoint

Once you've loaded Nymph, you can set up a REST endpoint for the Nymph JavaScript object. You do this using the NymphREST module.

```php
$NymphREST = $require('NymphREST');

if (in_array($_SERVER['REQUEST_METHOD'], array('PUT', 'DELETE'))) {
	parse_str(file_get_contents("php://input"), $args);
	$NymphREST->run($_SERVER['REQUEST_METHOD'], $args['action'], $args['data']);
} else {
	$NymphREST->run($_SERVER['REQUEST_METHOD'], $_REQUEST['action'], $_REQUEST['data']);
}
```

Now you are ready to load Nymph in your JavaScript.

# Loading Nymph in JavaScript

## Requirements

Nymph requires JavaScript Promises. Promise objects may already be supported in your target browsers, but if they aren't, you can use the polyfill from promisejs.org to add support.

```html
<script type="text/javascript">
  (function(){
    var s = document.createElement("script"); s.setAttribute("src", "https://www.promisejs.org/polyfills/promise-5.0.0.min.js");
    (typeof Promise !== "undefined" && typeof Promise.all === "function") || document.getElementsByTagName('head')[0].appendChild(s);
  })();
</script>
```

If you are using RequireJS, a module named 'Promise', returning the Promise class, must be present. You can add this if it is only available as a global variable.

```js
define("Promise", [], function(){
  return Promise;
});
```

## Loading the Nymph Object

If you are using RequireJS, set up your configuration in a module named 'NymphOptions'.

```html
<script>
  define('NymphOptions', [], function(){
    return {
      restURL: 'path/to/your/rest/endpoint'
    };
  });
</script>
```

Or, if you aren't using RequireJS, set up your configuration in a global variable named `NymphOptions`.

```html
<script>
  NymphOptions = {
    restURL: 'path/to/your/rest/endpoint'
  };
</script>
```

Include the main Nymph JS file and the Entity JS file.

```html
<script src="src/Nymph.js"></script>
<script src="src/Entity.js"></script>
```

And lastly, include all your custom classes. These correspond to the ones you included in PHP. Again, in this example, we'll include the ones from the code examples.

```html
<script src="examples/classes/Employee.js"></script>
<script src="examples/classes/Todo.js"></script>
```

Now, you can begin using Nymph in JavaScript.

```js
// Create an entity.
var entity = new Employee();
entity.set({
  "name": "John Doe",
  "title": "Senior Person",
  "salary": 5000000,
  "start_date": (new Date().getTime()) / 1000
});
entity.save().then(function(john){
  alert("Yay, it worked. Here's John: \n"+JSON.stringify(john));
}, function(errObj){
  alert("Uh oh, it didn't work. Here's the error: \n"+errObj.textStatus);
});

// Retrieve an entity.
Nymph.getEntity({"class":"Employee"}, {"type":"&","tag":["employee"]}).then(function(entity){
  alert("Here's an employee: \n"+JSON.stringify(entity));
}, function(errObj){
  alert("Uh oh, it didn't work. Here's the error: \n"+errObj.textStatus);
});
```

Remember that if you use RequireJS, you'll need to wrap these statements in `require` calls. Nymph Entity class modules all have the prefix 'Nymph'.

```js
require(['NymphEmployee'], function(Employee){
  var entity = new Employee();
  // more code
});

require(['Nymph', 'NymphEmployee'], function(Nymph){
  Nymph.getEntity({"class":"Employee"}, {"type":"&","tag":["employee"]}).then(function(entity){
    // more code
  });
});
```

**:grinning: Congratulations! You've set up Nymph in both PHP and JavaScript!**

Now go build an amazing app! :punch: (Fist bump!)