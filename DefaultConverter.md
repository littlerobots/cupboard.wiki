Central to Cupboard is converting `Cursor`s to entities and entities to `ContentValues`. In Cupboard the implementation of such `Converter` is pluggable, that means that what an entity consists of is determined by the `Converter`. In most cases however, the `DefaultConverter` should suffice.

This chapter describes what kind of entities are supported by the `DefaultConverter`.

# Entities

An entity is a Plain Old Java Object (POJO) with a default empty constructor and one required field named `_id` of type `Long`. The simplest possible entity therefore is this:

    :::java
    public class ThisMakesNoSense {
      public Long _id;
    }

Entity fields may have the following visibility: `private`, `package`, `protected` or `public`. We recommend to have entities that consist of `public` fields and no getters or setters, making an entity a simple data holder.


If you require getters and setters or if you feel that a POJO should have them for some reason, note that the getter or setter is never used when converting from a `Cursor` or to `ContentValues`.

The POJO can consist of the following field types:

* All primitive types and their boxed equivalents, such as int, long, float, Integer, Long, Float etc

* java.lang.String

* java.util.Date

* byte[], a byte array for binary data

* Any registered entity, including self-references

## Embedded entities
Cupboard does not currently maintain a relational model. Embedded entities are just a convenience so that you don't have to copy over id's all the time. When you `get()` an entity which has another entity as a field, only the `_id` of the entity in that field will be set. 

For example, when you get a `book` class which has a `Book.author` field, `Book.author._id` will be set, but no other fields of the `author` field will be. To get (a new instance) of the `Author` you should do a `get()` passing in the field when [using a database](withDatabase) or by uri for when [using a content provider](withContext).
