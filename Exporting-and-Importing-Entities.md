Nymph provides a method for exporting and importing entities, regardless of which driver is currently in use. This makes it very easy to backup, restore, duplicate, and move an entire database of entities, even with different database drivers.

The entity manager has the following methods for exporting and importing entities:

- `export` - Export entities to a file.
- `exportPrint` - Export entities to the client as a downloadable file.
- `import` - Import entities from a file.

<div dir="rtl">Exporting and Importing Entities</div>

```php
// Make sure the script doesn't terminate
// before the entities are exported/imported.
@set_time_limit(3600);

use Nymph\Nymph as Nymph;

// Export entities to a file.
Nymph::export($filename);

// Export entities to the client.
Nymph::exportPrint();

// Import entities from a file.
Nymph::import($filename);
```

The format of an entity export file is simple, and readable by all drivers. The file extension, NEX, stands for Nymph Entity eXchange. Here is an example of an exported entity file.

<div dir="rtl">Example Entity Export File</div>

```
# Nymph Entity Exchange
# Nymph version 1.0.0
# sciactive.com
#
# Generation Time: Tue, 05 Jul 2011 09:56:14 -0700
#
# UIDs
#
<com_sales_sale>[1]
#
# Entities
#
{1}<user>[com_user,user,enabled]
    cdate="d:1309884676.464271068572998046875;"
    mdate="d:1309884676.464293003082275390625;"
    abilities="a:2:{i:0;s:10:\"system\/all\";i:1;s:14:\"com_user\/login\";}"
    groups="a:0:{}"
    inherit_abilities="b:1;"
    address_type="s:2:\"us\";"
    addresses="a:0:{}"
    attributes="a:0:{}"
    username="s:5:\"admin\";"
    salt="s:32:\"7d5bc9dc81c200444e53d1d10ecc420a\";"
    password="s:32:\"f066801b0b70491f397ad37b51b7e278\";"
    name_first="s:6:\"Hunter\";"
    name_middle="s:0:\"\";"
    name_last="s:6:\"Perrin\";"
    name="s:13:\"Hunter Perrin\";"
    email="s:20:\"hunter@sciactive.com\";"
    phone="s:0:\"\";"
    fax="s:0:\"\";"
    timezone="s:0:\"\";"
    address_1="s:0:\"\";"
    address_2="s:0:\"\";"
    city="s:0:\"\";"
    state="s:0:\"\";"
    zip="s:0:\"\";"
    address_international="s:0:\"\";"
```
