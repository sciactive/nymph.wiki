# App Template Setup (The easy way)

You can use the app template to set up Nymph and Nymph PubSub for you. All you need to install is Docker.

[Nymph App Template](https://github.com/hperrin/nymph-template)

# Manual Setup (The hard way)

You can manually set up Nymph PubSub if you don't want to use the app template. Once you've followed the instructions for setting up a Nymph server, you're ready to set up a PubSub server.

Setting up a Nymph PubSub server is very similar to setting up the REST endpoint. One key difference is that you must run the PHP file you create in order to run the server. Nymph PubSub does not use your web server to accept connections. It opens its own port to accept [WebSocket](https://en.wikipedia.org/wiki/WebSocket) connections.

Create a file which you will run to launch your PubSub server. In the nymph-examples repo, it is named [pubsub.php](https://github.com/sciactive/nymph-examples/blob/master/examples/pubsub.php). Add anything you need to configure Nymph.

Before you start setting everything up, you should make sure the file was called from the command line.

```php
if (php_sapi_name() != "cli") {
  die("You can only run pubsub.php from the command line.");
}
```

The first step is to create your config array. You can see the available configuration options in the [PubSub defaults file](https://github.com/sciactive/nymph-pubsub/blob/master/conf/defaults.php).

```php
$config = [
  'port' => 8080
];
```

Make sure Nymph is connected, and load all of the classes you'll need (unless you're using an autoloader).

```php
\Nymph\Nymph::connect();
require 'MyEntity.php';
require 'MyOtherEntity.php';
```

Now create and run the server loop.

```php
$server = new \Nymph\PubSub\Server($config);
$server->run();
```

You can look in the [example PubSub server](https://github.com/sciactive/nymph-examples/blob/master/examples/pubsub.php) to see how to make this process a daemon.