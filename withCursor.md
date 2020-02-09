# Working with Cursors

Android APIs often require or return `Cursor` objects for working with a list of results. When [working with databases](withDatabase) or [content providers](withContext) Cupboard allows you to convert a query result to a `Cursor`. If you need to convert from a cursor to an entity or an entity iterator, then you use `withCursor()`.

## Getting the first result from a cursor

    :::java
    Cursor cursor = ... // should not be null!
    // Get the first result from this cursor as a Book, note that the cursor is not closed
    Book book = cupboard().withCursor(cursor).get(Book.class);

## Iterate over the results

    :::java
    Cursor cursor = ... // should not be null!
    QueryResultIterable<Book> itr = cupboard().withCursor(cursor).iterate(Book.class);
    for (Book book : itr) {
      // iterate over books
    }
    // if you need to close the cursor
    itr.close();