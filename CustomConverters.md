Custom converters
=================
It's usually a good strategy to keep the object model within an app simple: not using complex types, and denormalize complex
relationships so that they are easier to store and query for. But sometimes it's necessary or convenient to use an existing
model. For example, a data model that is used in an API. When using such models the default conversion strategy that 
Cupboard offers might not work resulting in runtime errors that an entity cannot be stored.

Fortunately, Cupboard offers a pluggable way to configure how entities are converted from a `Cursor` and to a `ContentValues`
object.

FieldConverters
===============
An entity consists of _fields_ or _properties_. Each type of property ultimately needs to be converted to a value that can be
put in a database column. For example, a `java.lang.String` will be converted to a SQLite `TEXT` column and by default, a 
`java.util.Date` object will be stored as a SQLite `NUMBER` column.
`FieldConverter`s allow for a way to convert a single field type to a column value and from a cursor value. Cupboard allows 
to register both a single `FieldConverter` for a specific field type, or one or more `FieldConverterFactory` instances
that can be used to support multiple types, or more complex types, like generic collections. Using a `FieldConverter` it is 
possible to virtually map any type to a single column, as long as you can think of a proper representation to store it in.

SQLite defines `TEXT`, `NUMBER`, `REAL` and `BLOB` as column types, and Cupboard adds one more called `JOIN`. A `JOIN` column 
indicates that the column value is never _stored_ in the database, it assumes that the column value is computed in some way,
typically from a SQL join query (hence the name). By specifying `JOIN` as the column type that a `FieldConverter` returns, 
it is possible to define _computed_ or _read only_ field types.

It's also possible to ignore a particular type, by creating a `FieldConverter` that returns `null` for it's column type.
By default the `ReflectiveEntityConverter` (see below) will ignore `transient`, `final` and `static` fields and, if annotations 
are enabled, fields annotated with `@Ignore`.

`FieldConverter` and `FieldConverterFactory` are registered by creating a `Cupboard` instance using `CupboardBuilder`. 

If you want the instance created with `CupboardBuilder` the one that is returned when using `cupboard()` (you usually will), don't forget to call `CupboardFactory.setCupboard()` with the created instance of `Cupboard`. 

EntityConverters
================
Like we mentioned, entities consist of multiple fields. But an entity also maps to a database table name. `EntityConverter`s let you specify
how an entity is converted from a `Cursor` or to a `ContentValues` object. Note that an `EntityConverter` acts on all properties of the entity,
whereas a `FieldConverter` handles a single field type. Typically an `EntityConverter` will query Cupboard for the appropriate `FieldConverter` and use
that to build up the `ContentValues` object. An `EntityConverter` specifies how a entity field will be mapped to a database column, by specifying the name and
the column type, and it specifies the table name.

Cupboard provides a default `ReflectiveEntityConverter` which you can use as a sub class to tweak how specific entity types are converted. You can also
replace the default converter by your own for all entity types. Either way you would register a `EntityConverterFactory` using `CupboardBuilder` to do that.

Summary
=======
If you have some types which Cupboard can't persist by default, or shouldn't persist, you probably need a custom `FieldConverter` and optionally a `FieldConverterFactory`.
If you need to tweak how a specific entity is converted, you probably want to register an `EntityConverterFactory` that returns a sub class of
`ReflectiveEntityConverter` with the necessary adjustments.
If you want to change how entities are stored in the database, for example, store everything as JSON blobs, you need to register a `EntityConverterFactory`
that handles any entity. 

Example
=======
[This gist][1] shows an example of how a `FieldConverter` and `EntityConverter` can be used to store a property as a json string using Gson.

[1]:https://gist.github.com/hvisser/7c10d433bbf01306f158
