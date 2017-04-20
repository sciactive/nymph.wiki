To create an entity, you can call the `factory` static method of an entity's class in PHP, or just instantiate the class in JavaScript (or PHP). The benefit of using the factory method is that it can return an object wrapped in another object. Tilmeld uses this feature to provide access controls through method interception on entities. The `Entity` class takes a GUID as an argument, which it will use to attempt to load. It would return the entity with the GUID or, if it didn't exist or no GUID was provided, a new entity. However, if an author chooses, the factory method of an inheriting class can take any other arguments. To check that an entity is a new entity (it hasn't been saved), check that the GUID has not been set.

<div dir="rtl">Creating an Entity</div>

```php
// Using the Entity class.
$newEntity = \Nymph\Entity::factory();

// Using a custom class.
$blogPost = BlogPost::factory();

// Using the regular instantiation method.
$definitelyEntityClass = new \Nymph\Entity();

// Check that the entity is new.
if (isset($newEntity->guid))
  echo 'This entity is not a new entity!';
```
```js
// Using the Entity class.
var newEntity = new Entity();

// Using a custom class.
var blogPost = new BlogPost();

// Check that the entity is new.
if (newEntity.guid)
  alert('This entity is not a new entity!');
```

Much like blogs in many blogging systems, entities are organized using tags. Entity tags are not supposed to be added by the user, as this could allow them to create or manipulate users, groups, configurations, or any other thing you're storing with entities. It may seem inviting to use the entity tags to store user provided data, but don't!

Be very cautious when saving an entity in another entity's variable. If the referenced entity is newly created and does not have a GUID, Nymph will not be able to retrieve it later. Always save the referenced entity first.

<div dir="rtl">Saving a Referenced Entity the Wrong Way</div>

```php
$entity = \Nymph\Entity::factory();
$entity->foo = \Nymph\Entity::factory();

$entity->save(); // foo hasn't been saved yet!

$entity->foo->bar = 'It works!';
$entity->foo->save();

$guid = $entity->guid;
unset($entity);
$entity = \Nymph\Nymph::getEntity($guid);

isset($entity->foo->guid); // False
echo $entity->foo->bar; // Outputs nothing.
```
<div dir="rtl">Saving a Referenced Entity the Right Way</div>

```php
$entity = \Nymph\Entity::factory();
$entity->foo = \Nymph\Entity::factory();

$entity->foo->bar = 'It works!';
$entity->foo->save(); // Saving the referenced entity first! :)
$entity->save(); // now foo has been saved.

$guid = $entity->guid;
unset($entity);
$entity = \Nymph\Nymph::getEntity($guid);

isset($entity->foo->guid); // True
echo $entity->foo->bar; // Outputs 'It works!'.
```

> :warning: Caution: Since the referenced entity's class name is stored in the reference on the parent entity and used to retrieve the referenced entity using the same class, if you change the class name in an update, you need to reassign the referenced entity and save the parent.

When an entity is loaded, it does not request its referenced entities from Nymph. This is done the first time the variable/array is accessed. The referenced entity is then stored in a cache, so if it is altered elsewhere, then accessed again through the variable, the changes will not be there. Therefore, you should take great care when accessing entities from multiple variables. If you might be using a referenced entity again later in the code execution (after some other processing occurs), it's recommended to call `clearCache` in PHP or `refresh` in JavaScript.

In JavaScript, the `readyAll` method can be used to awaken all sleeping references in the entity's data. This is the most convenient way to do this, since, unlike in PHP, the sleeping reference can't just be loaded when it is first accessed.