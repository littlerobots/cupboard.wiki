# Working with ContentProviders

A common Android architecture is to have data access in a `ContentProvider`. A ContentProvider is an abstraction of something that, well, provides content. More often than not though, a content provider manages a `SQLiteDatabase` and lets you insert, update, delete and query the database through content Uris. In the ContentProvider implementation you can use Cupboard like described in [working with databases](withDatabase). When we talk about storing and getting data, we assume these operations are implemented in the [ContentProvider](http://developer.android.com/reference/android/content/ContentProvider.html) that is accessed.

This chapter shows you how to work with your entities and pass them on to a ContentProvider.

To operate on a [ContentProvider](http://developer.android.com/reference/android/content/ContentProvider.html) you use the `withContext()` method.

## Registering entities

Like when [working with databases](withDatabase) you'll need to `register()` your entities. In the common case however, you do this in your ContentProvider so there's no need to do that again. Otherwise, we recommend to put the static initializer block shown in [registering entities](RegisterEntities) in an `Application` class.

## Storing objects
To store an object just call `withContext(context).put()` with the base Uri of your content provider. Cupboard assumes these are REST-like. If your 'Books' Uri is something like `content://com.example.provider/books` then Cupboard assumes that the Uri for the book with id 12 will be `content://com.example.provider/books/12`.

Here's how you `put()` an object:

    :::java
    static final Uri BOOK_URI = Uri.parse("content://com.example.provider/books");
    Book book = ...
    Uri uri = cupboard().withContext(getContext()).put(BOOK_URI, book);

If `book` has it's `_id` field set, `ContentResolver.insert()` is called on the Uri `content://com.example.provider/books/12`, assuming _id is 12. 

If _id is not set `ContentResolver.insert()` is called on the Uri `content://com.example.provider/books`

## Getting objects
To get an entity by id, you construct an Uri for the entity.

    :::java
    // The book id is encoded in the Uri
    Uri bookUri = ContentUris.withAppendedId(BOOKS_URI, 12);
    Book book = cupboard().withContext(getContext()).get(bookUri, Book.class);

This will get the book with id 12 and return it. If there's no book with id 12, `null` will be returned.
Under the covers, `ContentResolver.query()` will be called on the Uri and if a `Cursor` is returned, the first result will be returned as the entity. Then the cursor will be closed for you.

To query for books, use `query()`:

    :::java
    // get the first book in the result
    Book book = cupboard().withContext(getContext()).query(BOOKS_URI, Book.class).get();
    // Get the cursor for this query
    Cursor books = cupboard().withContext(getContext()).query(BOOKS_URI, Book.class).getCursor();
    try {
      // Iterate books
      QueryResultIterable<Book> itr = cupboard().withContext(getContext()).query(BOOKS_URI, Book.class).query();
      for (Book book : itr) {
        // do something with book
      }
    } finally {
      // close the cursor
      itr.close();
    }
    // Get the first matching book with title Android
    Book book = cupboard().withContext(getContext()).query(BOOKS_URI, Book.class).withSelection("title = ?", "Android").get();

The result of `query()` can be returned as a single entity, an iterable of entities or a `Cursor`.

## Updating objects
In contrast to [withDatabase()](withDatabase), there's no `update` since this is the same as doing it through `ContentResolver`:

    :::java
    // This is standard Android framework code
    ContentValues values = new ContentValues(1);
    values.put("title", "Android")
    // update all books where the title is 'android'
    getContentResolver().update(BOOKS_URI, values, "title = ?", new String[] { "Android" });

## Deleting objects
For deleting an object there's `delete()` which is used to delete a single entity, given the entity.
    
    :::java
    // by passing in the entity, will append book._id to the Uri
    cupboard().withContext(getContext()).delete(BOOKS_URI, book);

If you need to delete by selection, just use `ContentResolver` like in the `update()` example.

## Tips and tricks

### Entity to ContentValues
If you need to call into `ContentResolver` and need a `ContentValues` object for an entity, you can call `withEntity()` to do the conversion.

    :::java
    ContentValues values = cupboard().withEntity(Book.class).toContentValues(book);
    // you can also reuse ContentValues
    values = cupboard().withEntity(Book.class).toContentValues(book, values);

### Cursor to entity or entities

See [working with Cursors](withCursor)

### Multiple operations

If you are doing multiple operations on a content provider and getting tired of typing `withContext()` you can simply store the `ProviderCompartment` in a local variable like this:

    :::java
    public void doDataStorageWork(Book book) {
     ProviderCompartment pc = cupboard().withContext(getContext())
     pc.put(BOOKS_URI, book);
     Book other = pc.get(ContentUris.withAppendedId(BOOKS_URI, 15), Book.class);
    }