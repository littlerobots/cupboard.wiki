# Working with databases

The main goal of Cupboard is storing objects in a `SQLiteDatabase`. This chapter will show you how to work with a database and minimize the amount of SQL.

Most Android code will use [SQLiteOpenHelper](http://developer.android.com/reference/android/database/sqlite/SQLiteOpenHelper.html) to create and manage the database connection. If you are not using `SQLiteOpenHelper` you probably should, but if you get a `SQLiteDatabase` reference from somewhere else in your code, from a third party library for example, then this chapter is also for you.

To operate on a database you use the `withDatabase()` method.

## Setting up the database

Cupboard requires that you register your entities in advance. The best way to do this is by using a static initializer block in your `SQLiteOpenHelper`. Here's an example:


    :::java
    import static nl.qbusict.cupboard.CupboardFactory.cupboard;
    import android.content.Context;
    import android.database.sqlite.SQLiteDatabase;
    import android.database.sqlite.SQLiteOpenHelper;

    public class CupboardSQLiteOpenHelper extends SQLiteOpenHelper {
        private static final String DATABASE_NAME = "myapp.db";
        private static final int DATABASE_VERSION = 1;

        static {
            // register our models
            cupboard().register(Book.class);
            cupboard().register(Author.class);
        }

        public CupboardSQLiteOpenHelper(Context context) {
            super(context, DATABASE_NAME, null, DATABASE_VERSION);
        }

        @Override
        public void onCreate(SQLiteDatabase db) {
            // this will ensure that all tables are created
            cupboard().withDatabase(db).createTables();
            // add indexes and other database tweaks
        }

        @Override
        public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
            // this will upgrade tables, adding columns and new tables.
            // Note that existing columns will not be converted
            cupboard().withDatabase(db).upgradeTables();
            // do migration work
        }
    }

*Note that there's nothing to extend or override. This is just a standard `SQLiteOpenHelper` with a few calls to Cupboard mixed in. If you are using your own `SQLiteOpenHelper` it should be very easy to add these calls to your existing code.*

First we import Cupboard using a static import. Then we have the static initializer block to register the entities. Then we can either create or update the database schema using 

    :::java
    cupboard().withDatabase(db).createTables();

or 

    :::java
    cupboard().withDatabase(db).upgradeTables();

If you are not using `SQLiteOpenHelper` then you should still `register()` in a static initializer and `createTables()` or `updateTables()` to set up the schema.

## Storing objects

Your model must have declared an _id value, of type Long. (so it can be null).

To store an object just call `withDatabase(db).put()`.

    :::java
    Book book = ...
    long id = cupboard().withDatabase(db).put(book);

If `book` has it's `_id` field set, then any existing book with that id will be replaced. If `_id` is `null` then a new book will be created. In both cases the id is returned from `put()`.

## Getting objects
Getting an object by id is just as simple:

    :::java
    Book book = cupboard().withDatabase(db).get(Book.class, 12L);

This will get the book with id 12 and return it. If there's no book with id 12, `null` will be returned.

To query for books, use `query()`:

    :::java
    // get the first book in the result
    Book book = cupboard().withDatabase(db).query(Book.class).get();
    // Get the cursor for this query
    Cursor books = cupboard().withDatabase(db).query(Book.class).getCursor();
    try {
      // Iterate books
      QueryResultIterable<Book> itr = cupboard().withDatabase(db).query(Book.class).query();
      for (Book book : itr) {
        // do something with book
      }
    } finally {
      // close the cursor
      itr.close();
    }
    // Get the first matching book with title Android
    Book book = cupboard().withDatabase(db).query(Book.class).withSelection("title = ?", "Android").get();

The result of `query()` can be returned as a single entity, an iterable of entities or a `Cursor`.

## Updating objects
To completely update or replace an entity, use `put()`, but if you only want to update an entity partially, or update multiple entities at once, you can use `update()`. This usually used when getting the `ContentValues` in a `ContentProvider`.

    :::java
    ContentValues values = new ContentValues(1);
    values.put("title", "Android")
    // update all books where the title is 'android'
    cupboard().withDatabase(db).update(Book.class, values, "title = ?", "android");

## Deleting objects
Deleting is as simple as `put()` and `get()`.
    
    :::java
    // by id
    cupboard().withDatabase(db).delete(Book.class, 12L);
    // by passing in the entity
    cupboard().withDatabase(db).delete(book);
    // or by selection
    cupboard().withDatabase(db).delete(Book.class, "title = ?", "android");
    // delete all entries in a given table
    cupboard().withDatabase(db).delete(Book.class, null);

## Tips and tricks

### Entity to ContentValues
If you need to call into `SQLiteDatabase` for some reason, you can convert any registered entity to a `ContentValues` object

    :::java
    ContentValues values = cupboard().withEntity(Book.class).toContentValues(book);
    // you can also reuse ContentValues
    values = cupboard().withEntity(Book.class).toContentValues(book, values);

### Cursor to entity or entities

See [working with Cursors](withCursor)

### Getting the entity table
To get the SQL table for an entity don't just get the class name, use `withEntity()` or `getTable()`. If the implementation for mapping entities to tables changes, your code won't break.

    :::java
    String table = cupboard().withEntity(Book.class).getTable();
    // shortcut
    String table = cupboard().getTable(Book.class);

### Multiple operations

If you are doing multiple operations on a database and getting tired of typing `withDatabase()` you can simply store the `DatabaseCompartment` in a local variable like this:

    :::java
    public void doDatabaseWork(SQLiteDatabase database, Book book) {
     DatabaseCompartment dbc = cupboard().withDatabase(database);
     dbc.put(book);
     dbc.update(Book.class, "title = ?", "android");
    }