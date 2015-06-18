Setting up a Nymph PubSub server is very similar to setting up the REST endpoint. One key difference is that you must run the PHP file you create in order to run the server. Nymph PubSub does not use your web server to accept connections. It opens its own port to accept [Web Socket](https://tools.ietf.org/html/rfc6455) connections.

> :information_source: Note: Nymph PubSub uses the master branch of the [phpws](https://github.com/Devristo/phpws) library, which means that it requires "minimum-stability" in composer to be set to "dev".

Create a file which you will run to launch your PubSub server. In the nymph-examples repo, it is named [pubsub.php](https://github.com/sciactive/nymph-examples/blob/master/examples/pubsub.php). Add anything you need to configure Nymph.

The first step is to create your config array. You can see the available configuration options in the [PubSub defaults file](https://github.com/sciactive/nymph-pubsub/blob/master/conf/defaults.php).

```php
$config = [
  'port' => $myPort
];
```

Make sure Nymph is connected, and load all of the classes you'll need (unless you are using an autoloader).

```php
\Nymph\Nymph::connect();
require 'MyEntity.php';
require 'YourEntity.php';
```

Now create and run the server loop.

```php
$server = new \Nymph\PubSub\Server($config);
$server->run();
```

You can look in the [example PubSub server](https://github.com/sciactive/nymph-examples/blob/master/examples/pubsub.php) to see how to make this process a daemon.