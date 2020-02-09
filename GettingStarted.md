# Getting started

## Using Cupboard
To start using Cupboard, add the jar to your project and create a static import to Cupboard in your code like this:


    :::java
    import static nl.qbusict.cupboard.CupboardFactory.cupboard;

Now you can access Cupboard in your code like this:

    :::java
    public long storeBook(SQLiteDatabase database, Book book) {
      return cupboard().withDatabase(database).put(book);
    }

The above snippet takes a `Book` entity and stores it in the database, returning it's id. Easy!

## Entities

An entity in Cupboard is a plain old Java object (POJO). Cupboard uses reflection on the object fields and does not use any annotations, since reflecting on annotations in Android is really slow.

Entities classes need to be [registered](RegisterEntities) through `Cupboard.register()` before use.

Here's an entity example:

    :::java
    public class Book {
     public Long _id;
     public String title;
     public Author author;
     public Date publishDate;
    }

The entity field names correspond to their *column names* in SQLite. The table name will be named after the entity, in this case `Book`. Every entity should have a **_id** field which should be a `Long` so that it can be null too. This shouldn't be too surprising so far, Android API's that deal with a `Cursor` expect a column named **_id**.

A field can hold any primitive type or its boxed equivalent, a `java.util.Date`, or another entity.

## Operations
You can...

* Store an entity using a `put` which will create or update the entity

* Get an entity by id using a `get`

* Delete an entity using a `delete`

* Query for entities using `query`

When working with `withDatabase()` (see below) you can also `update` like in SQL.

## Compartments
In most non trivial applications you will be accessing your model in different components in your code. For example, your `ContentProvider` might hold the connection to the `SQLiteDatabase` that you access from an `Activity` or `Service`. 

Wouldn't it be a shame if you could only use your persistence library in the `ContentProvider`, and to be thrown back in the world of `ContentValues` in all other places?

This is why Cupboard is aware of these contexts:


    :::java
    SQliteDataBase db = getDatabase();
    // Put an entity in a database
    cupboard().withDatabase(db).put(book);
    Cursor cursor = getCursor();
    // Get the first result from this cursor
    Book book = cupboard().withCursor(cursor).get(Book.class);
    // or we can iterate all results
    Iterable<Book> itr = cupboard().withCursor(cursor).iterate();
    for (Book book : itr) {
      // do something with book
    }
    // Or store a book through a content provider
    Uri bookUri = ...
    cupboard().withContext(this).put(bookUri, book);
    // Maybe we need to pass the Book entity to another function that requires a ContentValues object
    ContentValues values = cupboard().withEntity(Book.class).toContentValues(book);
    // Or we might be building a list of ContentProviderOperations
    ArrayList<ContentProviderOperation> ops = new ArrayList<ContentProviderOperation>(10);
    Book newBook = new Book();
    ...
    cupboard().withOperations(ops).put(bookUri, book).put(bookUri, newBook);

## What's next?
Read on [working with databases](withDatabase) or [working with content providers](withContext) for the most common uses of the library.