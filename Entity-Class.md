As mentioned before, entities are organized using tags. To add, remove, and check tags, the methods `addTag`, `removeTag`, and `hasTag` are used, respectively. Each takes any number of tags or an array of tags as arguments.

<div dir="rtl">Manipulating Entity Tags</div>

```php
$entity = MyEntityClass::factory();

$entity->addTag('foo', 'bar');
$entity->hasTag('foo'); // True

$entity->removeTag('foo', 'bar');
$entity->hasTag('foo'); // False
```

```js
let entity = new MyEntityClass();

entity.addTag('foo', 'bar');
entity.hasTag('foo'); // True

entity.removeTag('foo', 'bar');
entity.hasTag('foo'); // False
```

To clear the cache of referenced entities, so that the next time one is accessed it will be pulled from the database, use the `clearCache` method in PHP and the `refresh` method in JavaScript.

<div dir="rtl">Clearing the Reference Entity Cache</div>

```php
$entity = MyEntityClass::factory();
$entity->foo = MyEntityClass::factory();
$entity->foo->bar = 'Old value.';
$entity->foo->save();
$entity->save();

$entity = \Nymph\Nymph::getEntity(['class' => 'MyEntityClass'], ['&', 'guid' => $entity->guid]);

$instOfFoo = \Nymph\Nymph::getEntity(['class' => 'MyEntityClass'], ['&', 'guid' => $entity->foo->guid]);
$instOfFoo->bar = 'New value.';
$instOfFoo->save();

echo $entity->foo->bar; // Outputs 'Old value.'
$entity->clearCache();
echo $entity->foo->bar; // Outputs 'New value.'
```

```js
let entity = new MyEntityClass();
entity.set('foo', new MyEntityClass());
entity.get('foo').set('bar', 'Old value.');
await entity.get('foo').save();
await entity.save();

entity = await Nymph.getEntity({'class': MyEntityClass.class}, {'type': '&', 'guid': entity.guid});

let instOfFoo = await Nymph.getEntity({'class' => MyEntityClass.class}, {'type': '&', 'guid': entity.get('foo').guid});
instOfFoo.set('bar', 'New value.');
await instOfFoo.save();

console.log(entity.get('foo').get('bar')); // Outputs 'Old value.'
await entity.refresh();
await entity.get('foo').ready();
console.log(entity.get('foo').get('bar')); // Outputs 'New value.'
```

Much like clearing the entity cache, you may need to refresh the entity's own data in PHP. Use the `refresh` method for this.

<div dir="rtl">Refreshing an Entity's Data</div>

```php
$entity = MyEntityClass::factory();
$entity->foo = 'Old value.';
$entity->save();

$instOfEnt = \Nymph\Nymph::getEntity(['class' => 'MyEntityClass'], ['&', 'guid' => $entity->guid]);
$instOfEnt->foo = 'New value.';
$instOfEnt->save();

echo $entity->foo; // Outputs 'Old value.'
$entity->refresh();
echo $entity->foo; // Outputs 'New value.'
```

As you've already seen in the examples, to save an entity, use the `save` method. Likewise, to delete the entity, use the `delete` method. You can also call the `saveEntity`, `deleteEntity`, and `deleteEntityById` methods of Nymph. The `Entity` class uses these methods.

<div dir="rtl">Different Ways of Saving and Deleting Entities</div>

```php
$entity = MyEntityClass::factory();

// Save the entity.
$entity->save();
// or
\Nymph\Nymph::saveEntity($entity);

// Delete the entity.
$entity->delete();
// or
\Nymph\Nymph::deleteEntity($entity);
// or
\Nymph\Nymph::deleteEntityById($entity->guid, MyEntityClass::ETYPE);
```

```js
var entity = new MyEntityClass();

// Save the entity.
entity.save().then(entity => {});
// or
Nymph.saveEntity(entity).then(entity => {});
// or
Nymph.saveEntities(arrayOfEntities).then(entities => {});

// Delete the entity.
entity.delete().then(() => {}, () => alert('uh oh'));
// or
Nymph.deleteEntity(entity).then(() => {}, () => alert('uh oh'));
// or
Nymph.deleteEntities(arrayOfEntities).then(() => {}, () => alert('uh oh'));
```

Several methods are provided by entities to find and compare them with other data. Entities cannot simply be checked using the == operator. It will almost always fail because of things like entity caching and sleeping references. Instead, you can use the following entity methods.

- `is` - Perform a less strict comparison of two entities. To return true, the entity and the object passed must meet the following criteria.
  - They must be entities.
  - They must have equal GUIDs. (Or both can have no GUID.)
  - If they have no GUIDs, their data must be equal.
- `equals` - Perform a more strict comparison of two entities. To return true, the entity and the object passed must meet the following criteria.
  - They must be entities.
  - They must have equal GUIDs. (Or both can have no GUID.)
  - They must be instances of the same class.
  - Their data must be equal.
- `inArray` - Check whether the entity is in an array. Takes two arguments, the array and a boolean `$strict`. If `$strict` is false, the function uses `is` to compare, and if it's true, the function uses `equals`.
- `arraySearch` - Search an array for the entity and return the corresponding key. Takes two arguments, the array and a boolean `$strict`. If `$strict` is false, the function uses `is` to compare, and if it's true, the function uses `equals`. This method may return 0, which evaluates to false, so you should use `inArray` if you are only checking whether the entity is in the array.

<div dir="rtl">Comparing Entities</div>

```php
$entity = MyEntityClass::factory(35); // Assuming this entity exists.
$entity2 = MyEntityClass::factory(35);
$entity->is($entity2); // True

$array = [null, $entity];
echo $entity->arraySearch($array); // Outputs '1'
```

```js
let entity = await new MyEntityClass(35).readyPromise; // Assuming this entity exists.
let entity2 = await new MyEntityClass(35).readyPromise;
entity.is(entity2); // True

const arr = [null, entity];
console.log(entity.arraySearch(arr)); // Outputs '1'
```

Nymph provides three methods to sort entities. Each one uses a different method of sorting.

- `hsort` - Sort an array of entities hierarchically by a specified property's value.
- `psort` - Sort an array of entities by parent and a specified property's value. If they have the same parent, their own value is used.
- `sort` - Sort an array of entities by a specified property's value.

<div dir="rtl">Sorting Entities</div>

```php
$cats = \Nymph\Nymph::getEntities(
    ['class' => FoobarCategory],
    ['&',
      'tag' => ['foobar', 'category']
    ]
  );

$caseSensitive = false;
$reverse = false;

// Sort categories hierarchically by their name.
\Nymph\Nymph::hsort($cats, 'name', 'parent', $caseSensitive, $reverse);
// Sort categories by their parent's name.
\Nymph\Nymph::psort($cats, 'name', 'parent', $caseSensitive, $reverse);
// Sort categories by their name.
\Nymph\Nymph::sort($cats, 'name', $caseSensitive, $reverse);
```

```js
let cats = await Nymph.getEntities(
  {'class': FoobarCategory.class},
  {'type': '&',
    'tag': ['foobar', 'category']
  }
);

const caseSensitive = false;
const reverse = false;

// Sort categories hierarchically by their name.
Nymph.hsort(cats, 'name', 'parent', caseSensitive, reverse);
// Sort categories by their parent's name.
Nymph.psort(cats, 'name', 'parent', caseSensitive, reverse);
// Sort categories by their name.
Nymph.sort(cats, 'name', caseSensitive, reverse);
```

Client side Nymph entities can use the `serverCall` JavaScript method to call methods on a server side instance of the entity. This allows you to use a method that isn't yet, or won't be, implemented on the client side. `serverCall` expects three parameters: method, params, dontUpdateAfterCall. "method" is the name of the method to call on the server side object. "params" is an array of the parameters to pass to the method. In ES5, you can use the `arguments` object for this, and it will be converted to a real array. "dontUpdateAfterCall", if set to true, will cause the method to not update the entity with the returned server side representation.

Normally, when you use this method, just before the promise is fulfilled, the entity's data will be replaced with that of the entity on the server side after the method was run. This will cause any awoken entities in the data of your entity to be replaced with sleeping entities, so you will have to run `readyAll` again. If you know that the server side method will not change any of the data on the entity, you can set "dontUpdateAfterCall" to true.

You can also call static methods on the server with `serverCallStatic`.

In order to be called from the client side, the method must be listed in the `clientEnabledMethods` or `clientEnabledStaticMethods` property in the PHP class. This guards against a user submitting tailored AJAX calls to perform potentially dangerous tasks on the server side. If the method is not listed, the AJAX request will fail with a 403 Forbidden status.

<div dir="rtl">Server Side Methods</div>

```js
todo.serverCall('archive', []).then(success => {
  if (!success) {
    alert("Couldn't archive "+todo.get('name'));
  }
}, errObj => {
  alert('Error: '+errObj.textStatus+"\nCouldn't archive "+todo.get('name'));
});

// You can also create a shortcut function to do the same thing in your class prototype.
// You can see this actually done in the class definition in examples/todo/Todo.src.js
class Todo extends Entity {

  // ...

  static archiveAllDone(onlyOlderThanDay, ...args) {
    return Todo.serverCallStatic('archiveAllDone', [onlyOlderThanDay, ...args]);
  }

  archive(...args) {
    return this.serverCall('archive', args);
  }
}

// You'd use them like this.
Todo.archiveAllDone(true).then(/* ... */);

let todo = new Todo();
todo.archive().then(/* ... */);
```
