## Initial Thoughts

1. We need an 'export' format that contains all data in a single file
2. the format should be version-independent (so we can backup in 4.1 and have a decent chance of restoring in 4.0)
3. The file need to contain both data and cover images

## Initial Conclusions

* Use an sqlite database
* it's OK to use the 'current' database format; but if we do then we need a very simple database layer that provides a cursor for each object type, including covers, and a list of object types. This layer would need updating with each database change

## Initial Plan

* restructure 'CatalogueDBAdapter' to have a new version for each new database version.
* opening a database file will do one of two things depending on parameters passed:
  1. Upgrade to the current format (this is the standard current behaviour)
  2. Return an 'archive' interface that gives access to object cursors as described above

## Implementation

We can use 'pragma user_version' in the same way DBHelper uses it: we can check the DB version, and then either upgrade as normal, or return the correct 'BookCatalogueArchive' implementation for that version.

We would need to add some tables to the database:

- objects (id int, name text)
- object_queries (id int, object_id int, queryToRetrieve text)

BookCatalogueArchive would allow any object from the 'objects' table to be retrieved using the query defined in 'object_queries'.

eg. 

    object(BookCatalogueArchive.BOOKS_ID, 'book');
    object_queries(1, BookCatalogueArchive.BOOKS_ID, 'select * from books');
    object(BookCatalogueArchive.AUTHORS_ID, 'author');
    object_queries(1, BookCatalogueArchive.AUTHORS_ID, 'select * from books');

...etc.

We could then call:

    Cursor c = BookCatalogueArchive.getObjectCursor(BookCatalogueArchive.BOOKS_ID);

...WORK IN PROGRESS...

Need to consider sub-objects. How to get book-authors. Perhaps:

   Cursor c = BookCatalogueArchive.getSubObjectCursor(BookCatalogueArchive.BOOKS_ID, BookCatalogueArchive.AUTHORS_ID);

...to return a list of full author details from the archive. This would include author names as well as IDs.

The basic idea is to support the flexibility we have with 'export.csv' -- no fixed IDs, no knowledge of structure beyond the obvious.






