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