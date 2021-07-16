## Generated Documentation
* [Repository](https://github.com/lightray22/andromeda-server-docs)
* [Doctum Output](https://lightray22.github.io/andromeda-server-docs/doctum_build)

The API documentation is generated using the `tools/mkdocs` script.

## Versioning Scheme
Andromeda follows the standard major.minor.patch version scheme.  

* New patch versions are only for bugfixes and security updates and shall not break any APIs.
* New minor versions may introduce new (optional) features but may not break APIs.
* New major versions may remove or change APIs (no restrictions).

The rules apply to both internal and external APIs.  External client programs must support the major version exactly. They should work with newer minor versions than they explicitly support, just without the newer functionality.  Server patch versions are not revealed to non-admin users.

## Core Singletons
`index.php` implements the basic Andromeda procedure.  It creates the `IOInterface`, `ErrorManager`, and `Main` objects, fetches input objects from the interface, runs them using `Main` and maps them to output, then commits Main and sends the output to the interface.

The `Main` class is the primary API for apps and contains references for all the global core objects.  The `Main` class takes instantiates and takes care of the database, framework config, loading apps, and multiplexing Run requests to the appropriate app.  It also has the primary commit/rollback interface.

The `IOInterface` takes care of abstracting the differences between HTTP and CLI and is used for input and output handling.  The `ErrorManager` class takes care of logging exceptions to the database and handling uncaught errors and exceptions. It also provides a `LogDebug()` interface for anyone in the code to log custom debug information. 

Both Main and ErrorManager can be fetched anywhere in the code using the static `GetInstance`.  Andromeda does not support an autoloader and class files must be manually included with require_once().  

## The Database

`Main` also constructs the global `ObjectDatabase`.  This is the object-oriented PDO-based database abstraction.  The basic database structure includes the `Database` class which sets up the PDO connection from config, tracks stats, and abstracts some of the differences between the different drivers.  The `ObjectDatabase` class inherits from this and provides the object-based interfaces that work between `BaseObject` and the lower level database.  All database objects inherit from `BaseObject`.  Objects represent their database fields/columns using classes in the `FieldTypes` database which all inherit from the basic `FieldTypes\Scalar`.  

When developing higher level code, your objects will use the facilities provided by `BaseObject` and `FieldTypes`.  You should not have to touch the ObjectDatabase or make any manual queries.  Every BaseObject at a minimum needs to fill out `GetFieldTemplate` which maps column names to `FieldTypes` instances, which is how the object structure is declared.  BaseObject provides a number of static functions for loading or deleting objects from the database.  New objects are created using the `BaseCreate` function, which should be wrapped by a custom `Create` function.  An instantiated object separates its fields into scalars, objects, and objectrefs (see below), all of which have functions for getting/setting their values.  

When the ObjectDatabase is told to commit, it will automatically save every modified object, building the appropriate query that updates every modified column.  Your code does not have to worry about actual SQL queries or saving anything.

The `scalar` field functions use FieldTypes including `Scalar` (just a plain value), `Counter` (a field that uses + to update the DB column rather than setting its absolute value) and `JSON` (a field that gets auto JSON encoded and decoded and can be set to an array).  

The `object` field functions deal with fields that link to other objects.  This uses the `ObjectRef` (constant type) or `ObjectPoly` (polymorphic type) FieldTypes.  Internally the linked objects ID is stored in the column. 

The `objectrefs` field functions deal with fields that link to arrays of other objects.  These use the `ObjectRefs` or `ObjectJoin` types.  These require that the objects in the array "point back" at this object using their own `ObjectRef`, so this is really just a convenience field.  E.g. if A has an array of B objects it would allow doing A->GetObjectRefs('b') rather than B::LoadByA('a').  The value stored in the actual DB column is just the reference count.  `ObjectJoin` is more complicated as it implements "many-to-many" relationships, which requires a 3rd "link" table to link the objects together (e.g. this is used for accounts/groups).

`StandardObject` is available and provides some convenience functions, such as always storing the `dates__created` for an object, organizing columns into some standard prefixes, and providing counter "limits" that check maximum values of counter fields.  This is optional.   

## Creating an App

When writing custom server side code, you'll need to create a new app.  An app named 'test' should exist as `apps/test/testApp.php`.  Apps inherit from `AppBase`.  Apps are all constructed with $API pointing to `Main` for convenience.  The basic functions your app will need to provide are `getUsage()` which returns the CLI usage strings, `getName()` which returns the app's name, and `Run()` which maps `Input` to a returned value (does the actual work).  

Apps also need to have a `metadata.json` that contains a JSON object with `api-version` (the API major version this app is compatible with), `version` the version of the app, and `requires`, an array of dependency apps.  If your app wants to use the framework's action logging capabilities, `getLogClass()` should return the name of your class that inherits from `BaseAppLog`.  

Your app also can implement its own commit() and rollback() routines by overriding the given stub functions.  If your app uses its own custom config, it should load it in its constructor.  In `Run()`, your app will need to switch based on the `$input->GetAction()` and then run the appropriate routine.  Any database tables your app requires should be represented with a `BaseObject`.  

If your app needs exceptions, they should inherit from `ServerException` or `ClientException`.  `Crypto.php` provides a wrapper around libsodium and `Utilities.php` provides other useful tools. Remember that all input is done via the `Input` object and all output is done by returning a value in `Run()`.  Your app should never use `$_GET` or `printr` or `echo` or anything similar as this breaks CLI/HTTP abstraction.  If your app needs to do its own binary/non-JSON output, it can use the interface's `SetOutputMode()` and `RegisterOutputHandler()` - see serverApp.php `PHPInfo()` for an example.  