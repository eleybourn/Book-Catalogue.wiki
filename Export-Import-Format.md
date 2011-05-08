The easiest way is to run an import (add 1 book first) and copy the format.

There are 24 potential fields in a standard CSV file (with " enclosing cells) All fields expect for author and title can be left blank.

1. _id: For new books this would be blank
1. author_details: The names of the authors - e.g. a book by Richard Morgan would be `Morgan, Richard` and a book by Buzz Aldrin and John Barnes would be `Aldrin, Buzz|Barnes, John`
1. title
1. isbn
1. publisher
1. date_published: in `yyyy-mm-dd` format
1. rating: `0-5`
1. bookshelf_id: would be blank or `1` for new books
1. bookshelf: Would be blank or `Default`
1. read: have you read this book `0` for no, `1` for yes
1. series_details: The series the book belongs to. The 4th book of the discworld series would be `Discworld (4)`
1. pages: How many pages in the book
1. notes: free notes
1. list_price: Exclude the $ sign
1. anthology: Is the book an anothology - `0` = no, `1` = yes all by the same author, `2` = yes by different authors
1. location: free text field
1. read_start: when did you start reading the book in `yyyy-mm-dd` format
1. read_end: when did you finish reading the book in `yyyy-mm-dd` format
1. format: One of `Paperback, Hard Cover, eBook, Audiobook, Guide / Companion`
1. signed: Is the book signed - `0` = no, `1` = yes
1. loaned_to: The name of the person the book is loaned to
1. anthology_titles: A pipe (|) delimited list of anthology titles. Each title is split into two parts. Part 1 the title itself, part 2 is the author. e.g. `All Cats Are Grey * Norton, Andre|The Assassin * Silverberg, Robert`
1. description: Free text description
1. genre: 
