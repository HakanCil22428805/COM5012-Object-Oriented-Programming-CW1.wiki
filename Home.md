# Smart Library Management System (SLMS)
## Requirements Specification
### Functional Requirements
1. View book

2. Search book by title

3. Search book by author

4. Borrow book

5. Check book availability

6. Check borrow limit

7. Return book

8. Reserve book

9. Manage book records

10. Add books to the library

11. Remove books from the library

### All users

* View book

* Search book by title

* Search book by author

* Check book availability

### Member

* Borrow book

* Check borrow limit

* Return book

* Reserve book

### Librarian

* Manage book records

* Add books to the library

* Remove books from the library

### Low-level descriptions
### 1. View Book

The system should allow users to view a list of all books in the library.

**Inputs:**

* None

**Outputs:**

* Book title

* Author

* Current status (Available, Borrowed, Reserved)

### 2. Search for a book

The system should allow users to search for a book by title or author.

**Inputs:**

* Search keyword (string)

**Outputs:**

* Matching book(s) with status information

### 3. Borrow a book

A member should be able to borrow a book if it is available and they have not exceeded the borrowing limit.

**Constraints:**

* A member may borrow a maximum of 5 books

**System behaviour:**

* If successful, the book status changes to borrowed

* If unsuccessful, an error message is displayed

### 4. Return a book

A member should be able to return a previously borrowed book.

**System behaviour:**

* Book status is updated to available

* The book is removed from the member's borrowed list

### 5. Reserve a book

A member should be able to reserve a book that is currently borrowed.

**Constraints:**

* A book may only have 1 active reservation

* Reservations expire after 3 days (simulated)

**System behaviour:**

* Book status changes to reserved

* Reservation is linked to the requesting member

### 6. Manage book records

A librarian should be able to add and remove books from the system.

**System behaviour:**

* Newly added books are marked as available

* Removed books are no longer visible in the catalogue

### 7. Add books to the library
A librarian can add new books to the library system.

**Inputs**

* Book title

* Author name

**Outputs**

* The book has been successfully added.

* Updated library collection

### 8. Remove books from the library

A librarian can remove an existing book from the library system.

**Inputs**

* Book title

* Author name

**Outputs**

* Successful removal of book

* Updated library collection
### Non-functional Requirements
### 1. Object-Oriented design

The system should be implemented using an object-oriented paradigm, demonstrating:

* Inheritance

* Encapsulation

* Polymorphism

### 2. Performance

All operations such as searching, borrowing, and returning books should be completed within 1 second under normal usage

### 3. Usability

The system should provide:

* Clear console output

* Meaningful error messages for invalid actions

### 4. Maintainability

The system should be:

* Modular, with clearly separated classes

* Easy to extend (e.g., adding an Administrator role in the future)

### 5. Reliability

The system should prevent:

* Borrowing unavailable books

* Exceeding the borrowing limit

* Invalid state transitions for books