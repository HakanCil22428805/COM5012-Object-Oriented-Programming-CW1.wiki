# Smart Library Management System (SLMS)
## Introduction
The Smart Library Management System (SLMS) is an application developed in C++ that simulates the core operations of a real library. The system allows different user roles to interact with the library catalogue and manage books according to their permissions.

The system was designed using Object-Oriented Programming (OOP) principles, including encapsulation, inheritance, and polymorphism, to create a modular and maintainable structure. The application also demonstrates dynamic memory allocation, role-based access control, and structured software development practices.

The project follows a structured development process including:
* Requirements specification
* Class diagram design
* Pseudocode modelling
* Implementation using C++
* Testing using structured test cases

The final system supports 3 user roles:
* Member - Can search, borrow, return, reserve books, and view borrowed books.
* Librarian - Can manage book records and view detailed book information.
* Admin - Can manage system users including member and librarians.

This structured approach ensures that the system is reliable, easy to maintain, and expandable for future improvements.
### Development Process
The system was developed using a structured software development approach:
1. Requirements analysis
* Identified system functionality and user roles.
2. System Design
* Created pseudocode and class diagrams.
3. Implementation
* Developed the system in C++ using object-oriented principles.
4. Testing
* Verified functionality using structured test cases.
5. Documentation
* Produced system documentation explaining the design and implementation.
This process ensured that the system was built in a logical, maintainable, and scalable way.
## Requirements Specification
### Functional Requirements
Functional requirements describe what the system must do. These were identified during the planning stage and guided the implementation of the system.
### Core Library Functions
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
### Additional System Features
12. View borrowed books

13. Add member

14. Add librarian

15. Edit user name

16. Delete user
### Role Permissions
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

* View borrowed books

### Librarian

* Manage book records

* Add books to the library

* Remove books from the library

### Admin

* Add member

* Add librarian

* Edit user name

* Delete user

These requirements ensured that each user role has clearly defined responsibilities and permissions.
### Low-level descriptions
### 1. View Book

The system should allow users to view a list of all books in the library.

**Outputs:**

* Book title

* Author

* Borrow status

* Reservation status

**Access Control:**

* Members shall not see the identity of the person who borrowed the book or reserved the book.

* Librarians shall see full details including the names of the people who borrowed the book and reserved the book.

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

* A book must not already be borrowed

**System behaviour:**

* If successful, the book status changes to borrowed

* If unsuccessful, an error message is displayed

### 4. Return a book

A member should be able to return a previously borrowed book only if they are the one who borrowed it.

**System behaviour:**

* Book status is updated to available

* The book is removed from the member's borrowed list

* If the book has an active reservation, it is automatically assigned to the reserved member.

**Restrictions:**

* A member cannot return a book they did not borrow.

* A book that is not borrowed cannot be returned.

### 5. Reserve a book

A member should be able to reserve a book that is currently borrowed.

**Constraints:**

* A book may only have 1 active reservation

* A member cannot reserve a book they have already borrowed

* A member cannot reserve an available book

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

### 9. View borrowed books

A member shall be able to view a list of books they have currently borrowed.

**Outputs:**

* Book Title

* Author

### 10. User management

An administrator shall be able to:

* Add Members

* Add Librarians

* Delete Members and Librarians

* Edit Member and Librarian names

* View all users

**Constraints:**

* User names must be unique

* Duplicate user names are not allowed

* A user cannot be renamed to an existing user name

* The Admin account cannot be deleted

### Access Control Rules

* Members cannot see who borrowed or reserved a book

* Librarians can see the names of the people who borrowed and reserved a book

* Only Members can borrow, return, and reserve books

* Only Librarians can manage book records

* Only Admin can manage users

### System Validation Rules

The system shall prevent:

* Borrowing unavailable books

* Exceeding borrow limit

* Returning books not borrowed by the user

* Reserving a book already reserved

* Reserving a book already borrowed by the same member

* Creating duplicate user names

* Invalid input in menus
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

* Proper role-based menu separation

### 4. Maintainability

The system should be:

* Modular, with clearly separated classes

* Easy to extend (e.g., adding an Administrator role in the future)

### 5. Reliability

The system should prevent:

* Borrowing unavailable books

* Exceeding the borrowing limit

* Invalid state transitions for books

## Class Diagram
1st Version of the class diagram
![Class Diagram](https://github.com/HakanCil22428805/COM5012-Object-Oriented-Programming-CW1/blob/main/Diagram.png)
Improved version of the class diagram
![Updated Diagram](https://github.com/HakanCil22428805/COM5012-Object-Oriented-Programming-CW1/blob/main/updated_diagram.png)