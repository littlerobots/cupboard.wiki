# Registering Entities

Before you can work with entities in Cupboard, you'll need tell Cupboard about your entities. When you try to operate on an entity that isn't registered Cupboard will throw an `IllegalArgumentException`.

The most common way to register your application's entities is to do it in a static initializer block within your `SQLiteOpenHelper` (or subclass).
The following example shows how to do that, and how to let Cupboard create and update tables.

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

If you are not using `SQLiteOpenHelper` you can also put the same static block in an `Application` class.
