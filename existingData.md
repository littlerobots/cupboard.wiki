# Working with existing data

Aside for using Cupboard for storing your own app data, you can also use it to integrate with existing data. Many Android framework api's give you a Cursor object which you can then pass on to [cupboard().withCursor()](withCursor) or you might want to access an existing database using [cupboard().withDatabase()](withDatabase) if you are migrating to Cupboard.

Generally, when dealing with existing data passed in a [Cursor](http://developer.android.com/reference/android/database/Cursor.html) you'll want to use a separate instance of Cupboard to do that, and not use the "global" instance that CupboardFactory.cupboard() gives you.

## Annotations

To make it easier to work with existing data, Cupboard has two annotations that can help.
The `@Column` annotation is for supplying a column name, while `@Ignore` is used to ignore entity fields without the need
for making the field `transient`. This is convenient if you are using other libraries that use the same model classes, for
example when serializing data using Gson or Jackson.

For schema definition purposes there's `@Index` and `@CompositeIndex`.

## Enabling annotations

For performance reasons annotations are not enabled by default. Especially on older versions of Android using reflection
in to access runtime annotations can be relatively slow.

To enable annotations, you construct a `Cupboard` instance using `CupboardBuilder` like this:

    ::java
    Cupboard cupboard = new CupboardBuilder().useAnnotations().build();
    
To enable 'global' annotation processing, just set the constructed `Cupboard` instance on `CupboardFactory`

    ::java
    CupboardFactory.setCupboard(new CupboardBuilder().useAnnotations().build());
    
### Enabling annotations for schema creation only

For an example using the `@Column` annotation can be found in [the sample][1]

When using `@Index` or `@CompositeIndex` it might be overkill to enable annotations in the global `cupboard()` instance. In that case, you can use `CupboardBuilder` to create an instance of Cupboard for creating the tables like this:

    ::java
    SQLiteDatabase db = ...
    Cupboard annotatedCupboard = new CupboardBuilder(cupboard()).useAnnotations().build();
    annotatedCupboard.withDatabase(db).createTables();

[1]:https://bitbucket.org/qbusict/cupboard/src/e7548ad8e9f8933240a6617facca3d6ecb7840e1/sample/src/main/java/nl/qbusict/cupboard/example/ContactsActivity.java?at=default    