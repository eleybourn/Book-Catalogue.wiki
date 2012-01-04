##Initial Features

###Import from GoodReads

This is pretty straight-forward. There are few fields that BC uses that are not provided by GR; we can simply request a sump of all of the users books, and load our database and shelves.

Missing items will/may include:

- covers (GR does not have as many available via the API as Amazon due to licensing problems)
- prices (probably could be obtained, but not guaranteed).

The key issue here will be speed. GR gives about 3k of text per book (averaged by a random sample of 20 books). So loading a large library will need to be done it background.

###Export to GoodReads

This is pretty straight-forward. The only data that can be exported is:

- book isbn & shelf data
- personal comments, rating & review
- 'have read'

The key issue here will be speed. To send a new book to GR required several API calls: one to lookup the GR book ID from the ISBN, and one per shelf the book is on, and one to update review/rating details.

The GR API terms require a limit of one update per second, so 1000 books, all on only one shelf, will require 6000 seconds to update, ignoring all web processing times, network failures or latency.

###Sync with GoodReads

* Ideally wants to be automatic, but can not really be done
* Has to be done semi-manually or as a 'reload'.

Current thinking is:



