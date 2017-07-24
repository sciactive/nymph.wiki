The technical documentation covers how to interact with Nymph once it is already set up. If you haven't set up Nymph yet, you can read through the [[Setup Guide]].

## Sections

- [[Creating Entities]]
- [[UIDs]]
- [[Entity Querying]]
- [[Subscribing to Queries]]
- [[Entity Class]]
- [[Extending the Entity Class]]
- [[PubSub Server Setup]]
- [[Exporting and Importing Entities]]

## Introduction

Nymph database abstraction for PHP and JavaScript. Data in Nymph is based on objects called entities. An entity is an object which can hold most types of data available in PHP and JavaScript, including other entities. Using Nymph to store data has several benefits over using SQL and plain JSON.

- Moving from one database backend to another is much easier with Nymph.
- Data storage is much easier and faster to code.
- Data querying is much easier and faster to code.
- Practically all of an app's code can be written on the client side.

Entities are not strictly structured, so data of any type can be added and saved just by assigning a variable on the entity and calling `save`. This makes data manipulation in Nymph very easy.

All entities are given a globally unique identifier (GUID), which is an integer between 0 and 2^53 (9007199254740992). No entities in the same Nymph database would ever have the same GUID. Nymph also provides UIDs, which are sequential and can be used to number entities (or anything else). UIDs can be used to provide a more visibly pleasing identifier for entities.

When selecting entities with Nymph, the class used to retrieve them determines which table Nymph will look in. If an entity is referenced in another entity's variable, the class is saved along with the GUID. When this variable is accessed later, Nymph will retrieve the referenced entity using the saved class.

> :warning: Caution: When changing an entity's class name, any entities referencing it must be resaved after setting the reference again using the new class name.