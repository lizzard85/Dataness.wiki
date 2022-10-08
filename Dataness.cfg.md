Dataness uses a config file to modify how the generator creates the code.

A config file should be named `Dataness.cfg` and be placed in the same folder the [.dane template](./.dane-Templates) files are stored in.

The config file should contain this:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<config xmlns="dataness.cfg" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="Dataness.cfg http://schema.dataness.dk/Config.xsd">
	<db connectionstring="Server=yourserver.com;Database=the_database_name;Uid=username;Pwd=password;" database="name_of_the_database" />
	<settings>
		<itemcollectionextensions generate="true" />
		<automaticvalidationrules generate="true" />
	</settings>
</config>
```

The config contains two types of entries, db and settings, these are described in detail below.

# DB
The **\<db\>** tag contains the connectionstring and the name of the database, this connectionstring is used by the generator to access the database to read the structure when generating the code. These informations is only used in the generator, not stored in any of the generated files.

# Settings
The **\<settings\>** tag is used to alter the way the generator builds the code. All settings have default values, and the generator can run without this if you don't need to change anything.

## itemcollectionextensions
This setting is used to control whether or not the generator creates the extension methods for the ItemCollections, to disable this, set generate to `false`. The default value is `true`.

For more info, have a look [here](./The-Generated-Code#itemcollectionextensions)

## automaticvalidationrules
This setting is used to control whether or not the generator creates automatic validation rules based in the database structure, to disable this, set generate to `false`. The default value is `true`.

For more info, have a look [here](./The-Generated-Code#validators)