# Pseudocode
Pseudocode was used during the design stage to outline the program logic before implementing it in C++
## System Startup
````
START SYSTEM

CREATE LibrarySystem

LOOP until user selects Exit

    DISPLAY main menu
        1. Login
        2. Exit

    INPUT choice

    IF choice = 1 THEN
        PROMPT user for username
        FIND user in LibrarySystem

        IF user exists THEN
            IF role = Member
                CALL MemberMenu()
            ELSE IF role = Librarian
                CALL LibrarianMenu()
            ELSE IF role = Admin
                CALL AdminMenu()
        ELSE
            DISPLAY "User not found"
        ENDIF

    ELSE IF choice = 2
        DISPLAY "System shutting down"
        EXIT LOOP
    ELSE
        DISPLAY "Invalid input"
    ENDIF

END LOOP

END SYSTEM
````

## View Books
````
FUNCTION ViewBooks()

IF library has no books
    DISPLAY "No books available"
    RETURN
ENDIF

FOR each book in library

    DISPLAY book title
    DISPLAY author
    DISPLAY status

    IF user role = Librarian
        DISPLAY borrower name (if borrowed)
        DISPLAY reserver name (if reserved)
    ENDIF

END FOR

END FUNCTION
````

## Search Book
````
FUNCTION SearchBookByTitle()

INPUT title

FOR each book in library
    IF book title matches input
        DISPLAY book details
        RETURN
    ENDIF
END FOR

DISPLAY "Book not found"

END FUNCTION
````

## Borrow Book
````
FUNCTION BorrowBook(Member)

INPUT book title

FIND book

IF book not found
    DISPLAY "Book not found"
    RETURN
ENDIF

IF member already borrowed this book
    DISPLAY "You already borrowed this book"
    RETURN
ENDIF

IF member borrow count >= 5
    DISPLAY "Borrow limit reached"
    RETURN
ENDIF

IF book status = Available

    SET book status = Borrowed
    SET borrower = member
    ADD book to member borrowed list

    DISPLAY "Book borrowed successfully"

ELSE IF book status = Reserved AND reserver = member

    SET status = Borrowed
    SET borrower = member
    REMOVE reservation
    ADD book to member borrowed list

    DISPLAY "Reserved book borrowed"

ELSE
    DISPLAY "Book not available"
ENDIF

END FUNCTION
````

## Return Book
````
FUNCTION ReturnBook(member)

INPUT book title

FIND book

IF book not found
    DISPLAY "Book not found"
    RETURN
ENDIF

REMOVE book from member borrowed list

IF book has reservation

    SET borrower = reserver
    ADD book to reserver borrowed list
    CLEAR reservation

    DISPLAY "Book automatically borrowed by reserver"

ELSE
    SET book status = Available
    CLEAR borrower

ENDIF

DISPLAY "Book returned"

END FUNCTION
````

## Reserve Book
````
FUNCTION ReserveBook(member)

INPUT book title

FIND book

IF book not found
    DISPLAY "Book not found"
    RETURN
ENDIF

IF book borrower = member
    DISPLAY "Cannot reserve your own borrowed book"
    RETURN
ENDIF

IF book status = Available
    DISPLAY "Book is available. Borrow instead"
    RETURN
ENDIF

IF book already reserved
    DISPLAY "Book already reserved"
    RETURN
ENDIF

SET book reservation = member
SET status = Reserved

DISPLAY "Book reserved successfully"

END FUNCTION
````

## Add Book (Librarian)
````
FUNCTION AddBook()

INPUT title
INPUT author

CREATE new book

SET status = Available

Add book to library collection

DISPLAY "Book added successfully"

END FUNCTION
````

## Remove Book (Librarian)
````
FUNCTION RemoveBook()

INPUT title

FIND book

IF book not found
    DISPLAY "Book not found"
    RETURN
ENDIF

REMOVE book from library

DISPLAY "Book removed successfully"

END FUNCTION
````

## Add Member
````
FUNCTION AddMember()

INPUT user name

IF user name already exists
    DISPLAY "User with this name already exists"
    RETURN
ENDIF

CREATE new member

ADD to user list

DISPLAY "Member added"

END FUNCTION
````

## Add Librarian
````
FUNCTION AddLibrarian()

INPUT user name

IF user name already exists
    DISPLAY "User with this name already exists"
    RETURN
ENDIF

CREATE new Librarian

ADD to user list

DISPLAY "Librarian added"

END FUNCTION
````

## Delete User
````
FUNCTION DeleteUser()

INPUT user name

FIND user

IF user not found
    DISPLAY "User not found"
    RETURN
ENDIF

REMOVE user from system

DISPLAY "User deleted"

END FUNCTION
````

## Edit User name
````
FUNCTION EditUser()

INPUT old user name
INPUT new user name

FIND user

IF user not found
    DISPLAY "User not found"
    RETURN
ENDIF

IF new user name already exists
    DISPLAY "User name already taken"
    RETURN
ENDIF

UPDATE user name

DISPLAY "User name updated"

END FUNCTION
````
Using pseudocode helped ensure that the program logic was clear and correct before writing the final code