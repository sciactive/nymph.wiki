To create a new type of data object in Nymph, you extend the `Entity` class. This is similar to creating a new table in a relational database. If you are going to use the class on the client side, you also need to create a corresponding JavaScript class. Below are two examples, one in PHP, and one in JavaScript. A more in depth explanation follows the examples.

<div dir="rtl">Extending Entity in PHP</div>

```php
/**
 * @property string $name The todo's text.
 * @property bool $done Whether it's done.
 */
class Todo extends \Nymph\Entity {
  const ETYPE = 'todo';
  protected $clientEnabledMethods = ['archive'];
  protected $whitelistData = ['name', 'done'];
  protected $protectedTags = ['archived'];
  protected $whitelistTags = [];

  public function __construct($id = 0) {
    $this->done = false;
    parent::__construct($id);
  }

  public function info($type) {
    if ($type == 'name' && isset($this->name)) {
      return $this->name;
    } elseif ($type == 'type') {
      return 'todo';
    } elseif ($type == 'types') {
      return 'todos';
    }
    return null;
  }

  public function archive() {
    if ($this->hasTag('archived')) {
      return true;
    }
    $this->addTag('archived');
    return $this->save();
  }
}
```

<div dir="rtl">Extending Entity in JavaScript</div>

```js
import Nymph from "Nymph";
import Entity from "NymphEntity";

export default class Todo extends Entity {

  // === Static Properties ===

  static etype = "todo";
  // The name of the server class
  static class = "Todo";

  // === Constructor ===

  constructor(id) {
    super(id);
    this.data.done = false;
  }

  // === Instance Methods ===

  archive(...args) {
    return this.serverCall('archive', args);
  }
}

Nymph.setEntityClass(Todo.class, Todo);
export {Todo};
```

In both cases, defaults are set in the constructor. In this case, the 'done' property is set to false.

The first difference between the two versions to take note is the order of the statements in the constructor. In the PHP class, `parent::__construct($id);` comes at the end of the constructor. This is necessary because any defaults set before this call will be overwritten by the parent constructor loading the entity. In the JavaScript class, `super(id);` comes at the beginning of the constructor. This is necessary because the class variables are set by the Entity class's constructor. Also, defaults will be overwritten when the AJAX call completes, meaning it is fine to set them after the parent constructor.

In both cases, the etype is set to "todo". The etype of an entity (specifically the one on the PHP class) determines which table the entity will be placed in. When you search for an entity, you give Nymph a class name. Nymph will use that class's etype to determine which table to search for entities. If you don't provide a class name, the `Entity` class and the "entity" etype will be used.

The `info` method in PHP is used to provide information about an entity. The standard pieces of information an entity can provide are:

- name - The name of the object.
- type - The type of data this object represents. (E.g., "user", "customer", "page".) This can be localized.
- types - The same as above, but pluralized. (E.g., "users".)
- url_view - The URL where this object can be viewed. If the currently logged in user doesn't have the ability to view it, or there is no URL to view it, this should return null.
- url_edit - The same as above, but for editing.
- url_list - The URL where this object, and others like it, can be found. (E.g., to a list of users.)
- icon - The class to apply for an icon representing this object. (Generally a Font Awesome or Bootstrap class.)
- image - The URL to an image representing this object.

The `$clientEnabledMethods` property and the `$clientEnabledStaticMethods` static property in PHP determine which methods and static methods can be called from the client using `serverCall` and  `serverCallStatic`. In the JavaScript class, the `return this.serverCall('archive', args);` statement takes advantage of this feature.

In JavaScript, the server class that corresponds to a client class is set in the `class` static property.

This example is compiled with Babel into ES5 using this .babelrc file:

```json
{
  "presets": [
    "env",
    "stage-3"
  ],
  "plugins": [
    "transform-class-properties",
    ["transform-es2015-modules-umd", {
      "globals": {
        "Todo.src": "Todo"
      },
      "exactGlobals": true
    }]
  ]
}
```

It uses the following NPM packages:

```sh
npm install --save-dev babel-cli babel-plugin-transform-class-properties babel-plugin-transform-es2015-modules-umd babel-preset-env babel-preset-stage-3
```

And this command: `babel Todo.src.js -o Todo.js` as the "build" script in package.json.