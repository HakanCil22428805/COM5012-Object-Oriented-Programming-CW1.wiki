| ID | TEST NAME | DESCRIPTION | INPUT | EXPECTED OUTPUT |
| --- | --- | --- | --- | --- |
| 1 | View books when library has books | User selects view books | Menu option: View Books | List of books showing Title, Author, Status |
| 2 | View books when library is empty | User attempts to view books with no books in system | View Books | Message: "No books available" |
| 3 | Search book by title (existing) | User searches for a book that exists | "1984" | Book details displayed |
| 4 | Search book by title (non-existing) | User searches for book that does not exist | "Unknown Book" | Message: Book not found |
| 5 | Search book by author (existing) | User searches using author name | "George Orwell" | Matching book(s) displayed |
| 6 | Search book by author (non-existing) | Search for an author not in system | "Unknown Author" | Message: Book not found |
| 7 | Borrow available book | Member borrows a book that is available | Borrow "1984" | Status changes to Borrowed |
| 8 | Borrow unavailable book | Member tries to borrow book already borrowed | Borrow "1984" | Message: Book not available |
| 9 | Borrow limit reached | Member tries to borrow more than 5 books | Borrow 6th book | Message: Borrow limit reached |
| 10 | Borrow updates status | Borrow book successfully | Borrow "The Hobbit" | Status becomes Borrowed |
| 11 | Return borrowed book | Member returns book they borrowed | Return "1984" | Status becomes Available |
| 12 | Return book not borrowed by member | Member attempts to return someone else's book | Return book | Message: You did not borrow this book |
| 13 | Reserve borrowed book | Member reserves book currently borrowed | Reserve book | Status becomes Reserved |
| 14 | Reserve available book | Member tries to reserve book that is available | Reserve book | Message: Reservation not allowed |
| 15 | Reserve own borrowed book | Member attempts to reserve book they already borrowed | Reserve book | Message: Cannot reserve your own borrowed book |
| 16 | View borrowed books | Member views their borrowed list | View Borrowed Books | List of books borrowed by member |
| 17 | View borrowed books when none | Member has not borrowed books | View Borrowed Books | Message: No borrowed books |
| 18 | Librarian adds book | Librarian adds new book | Title + Author | Book added successfully |
| 19 | Librarian removes book | Librarian removes existing book | Book title | Book removed successfully |
| 20 | Remove non-existing book | Librarian tries to remove book not in system | Title | Messgae: Book not found |