## Grunthos
I am wondering if there *may* be a place for a 'book details' view much like the editing view, but which merely displays the book. The things that made me consider this were:

- in the 'Edit Book' window it would be nice to use 'back' and 'forward' (left/right) gestures to go to the next book (without editing the book details and clicking 'save' or 'cancel').
- it would be great to scan an ISBN and go to the 'book details' screen (if present)

Once on the 'book details' screen, I would envisage the 'Menu' button should bring up a menu with the following functions:

- edit book (go to traditional editor)
- lend/return book
- delete book

Not sure what other functions would be useful. Any atomic operation on a book would be a candidat - eg. changing the cover, changing the rating, marking as 'Read'/'Not Read' etc.

In any case, I'd be interested in thoughts (especially those of the original author!)

## eleybourn
I like the idea. Maybe add a new tab (at the beginning of the tabs) which contains this information. You could also maybe replace the "Your Comments" tab with this details view and have the "comments" fields underneath.

## Grunthos
We may need a forum or something for design discussions, but in the mean time, I'd suggest something along the lines of:

<OL>
<LI>. Define some limited data types we can support in the first version: integer, real, date, isbn and string, possibly with some basic validation on some of them (like a range for numbers). Maybe even just start with strings. Store these in a table called attribute_types (say). Handling of these types will be hard-coded somewhere.

<LI>. Allow the user to create a new field for books. They provide:
<UL>
<LI> display name (eg. 'Date Eaten').
<LI> unique id (string name that is less pretty) eg. 'date_eaten'
<LI> the basic type (ed. 'Date' as above).
<LI> limits (length for string, min/max for numbers)
<LI> sort position
<LI> (Store these in a table called book_attribute_definitions (say)).
</UL>
<LI>Alter the 'Comments' tab (or edit tab) to include the custom fields at the end. These will be appended accoring to the provided sort position followed by the name.

<LI>Store the values in a table called book_attribute_values (say) when a book is edited.

<LI>Consider adding an 'attribute_group' field on attributes. Then, when displaying attributes always put the same group on one line. This would handle fields like 'series' and 'series #' which look best on one line.

<LI>(Maybe, perhaps in later version) Build a search/sort tool that allows queries to be constructed based on these attributes.

<LI>Consider which, if any, existing attributes should become custom attributes.

<LI>Consider, adding all existing attributes as 'intrinsic' types so that the search tool in 6 might be useable...

<LI>Bear in mind that sorting and searching on these attributes will be slower. We may in fact want to build a real table using the unique attribute IDs then issue the relevant 'ALTER TABLE' commands when a new attribute is defined. In this case, I would start with a table book_attributes(id foregn key ref book) and just append/delete columns as necessary. We would still need book_attribute_definitions to define the type and rules for each attribute.
</OL>