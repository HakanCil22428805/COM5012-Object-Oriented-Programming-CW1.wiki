Test cases were used to verify that the system behaves correctly under both valid and invalid conditions.

A total of 35 test cases were created to ensure comprehensive testing.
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
| 20 | Remove non-existing book | Librarian tries to remove book not in system | Title | Message: Book not found |
| 21 | Admin adds member | Admin creates new member account | Member name | Member added successfully |
| 22 | Admin adds librarian | Admin creates new librarian account | Librarian name | Librarian added successfully |
| 23 | Prevent duplicate member name | Admin adds member with existing name | Same name | Message: User already exists |
| 24 | Prevent duplicate librarian name | Admin adds librarian with existing name | same name | Message: User already exists |
| 25 | Admin edits member name | Admin updates member name | Old name -> New name | Name updated successfully |
| 26 | Admin edits librarian name | Admin updates librarian name | Old name -> New name | Name updated successfully |
| 27 | Admin deletes member | Admin deletes member account | Member name | Member removed successfully |
| 28 | Admin deletes librarian | Admin deletes librarian account | Librarian name | Librarian removed successfully |
| 29 | Delete non-existing user | Admin tries to delete user not in system | Name | Message: User not found |
| 30 | Login with valid user | User logs in with existing account | Username | Access to role menu |
| 31 | Login with invalid user | User logs in with non-existing username | Username | Message: User not found |
| 32 | Member cannot see the name of the person who borrowed the book | Member views books | View books | Show status but not the name of the person who borrowed the book |
| 33 | Librarian can see the name of the person who borrowed the book | Librarian views books | View Books | The name of the person who borrowed the book is displayed |
| 34 | Invalid menu input | User enters non-numeric | Letter input | Message: Invalid input |
| 35 | Exit system | User selects exit option | Menu option 0 | System shuts down |