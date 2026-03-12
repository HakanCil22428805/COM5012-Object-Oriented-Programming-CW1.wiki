# Pseudocode
## View book
FUNCTION viewBooks

&nbsp;&nbsp;&nbsp;&nbsp;FOR each book in library collection

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRINT title, author, status

&nbsp;&nbsp;&nbsp;&nbsp;END FOR

END FUNCTION
***
## Search book by title/author
FUNCTION searchBook(keyword)

&nbsp;&nbsp;&nbsp;&nbsp;FOR each book in library collection

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;IF keyword == book title OR book author THEN

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRINT book details

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;END IF

&nbsp;&nbsp;&nbsp;&nbsp;END FOR

END FUNCTION
***
## Check book availability
FUNCTION checkAvailability(book)

&nbsp;&nbsp;&nbsp;&nbsp;IF book status == Available THEN

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RETURN TRUE

&nbsp;&nbsp;&nbsp;&nbsp;ELSE

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RETURN FALSE

&nbsp;&nbsp;&nbsp;&nbsp;END IF

END FUNCTION
***
## Borrow book
FUNCTION borrowBook(member, book)

&nbsp;&nbsp;&nbsp;&nbsp;IF book is not Available THEN

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRINT "Book not available"

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;EXIT FUNCTION

&nbsp;&nbsp;&nbsp;&nbsp;END IF

&nbsp;&nbsp;&nbsp;&nbsp;IF member cannot borrow (limit reached)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRINT "Borrow limit reached"

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;EXIT FUNCTION

&nbsp;&nbsp;&nbsp;&nbsp;END IF

&nbsp;&nbsp;&nbsp;&nbsp;ADD book to member borrowed list

&nbsp;&nbsp;&nbsp;&nbsp;SET book status to borrowed

&nbsp;&nbsp;&nbsp;&nbsp;PRINT "Borrow successful"

END FUNCTION
***
## Check borrow limit
FUNCTION checkBorrowLimit(member)

&nbsp;&nbsp;&nbsp;&nbsp;IF member borrowed books count >= 5 THEN

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RETURN TRUE

&nbsp;&nbsp;&nbsp;&nbsp;ELSE

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RETURN FALSE

&nbsp;&nbsp;&nbsp;&nbsp;END IF

END FUNCTION
***
## Return book
FUNCTION returnBook(member, book)

&nbsp;&nbsp;&nbsp;&nbsp;SET book status to Available

&nbsp;&nbsp;&nbsp;&nbsp;REMOVE book from member borrowed list

&nbsp;&nbsp;&nbsp;&nbsp;PRINT "Book returned successfully"

END FUNCTION
***
## Reserve book
FUNCTION reserveBook(member, book)

&nbsp;&nbsp;&nbsp;&nbsp;IF book status == Borrowed THEN

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SET book status to Reserved

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LINK reservation to member

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRINT "Book reserved"

&nbsp;&nbsp;&nbsp;&nbsp;ELSE

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRINT "Reservation not allowed"

&nbsp;&nbsp;&nbsp;&nbsp;END IF

END FUNCTION
***
## Manage book records
FUNCTION manageBookRecords(librarian)

&nbsp;&nbsp;&nbsp;&nbsp;PRINT management options:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Add book

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Remove book

END FUNCTION
***
## Add books to the library
FUNCTION addBook(librarian, title, author)

&nbsp;&nbsp;&nbsp;&nbsp;CREATE new Book

&nbsp;&nbsp;&nbsp;&nbsp;ADD book to library collection

&nbsp;&nbsp;&nbsp;&nbsp;PRINT "Book added successfully"

END FUNCTION
***
## Remove books from the library
FUNCTION removeBook(librarian, title)

&nbsp;&nbsp;&nbsp;&nbsp;FIND matching book

&nbsp;&nbsp;&nbsp;&nbsp;IF found THEN

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REMOVE book from collection

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRINT "Book removed successfully"

&nbsp;&nbsp;&nbsp;&nbsp;ELSE

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRINT "Book not found"

&nbsp;&nbsp;&nbsp;&nbsp;END IF

END FUNCTION
***
## Main program
START PROGRAM

CREATE LibrarySystem

&nbsp;&nbsp;&nbsp;&nbsp;WHILE user does not exit

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRINT menu options

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GET user choice

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;IF choice = View Books THEN

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CALL viewBooks

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ELSE IF choice = Search Book THEN

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;INPUT keyword

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CALL searchBook(keyword)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ELSE IF choice = Borrow Book THEN

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CALL borrowBook(member, selectedBook)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ELSE IF choice = Return Book THEN

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CALL returnBook(member, selectedBook)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ELSE IF choice = Reserve Book THEN

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CALL reserveBook(member, selectedBook)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ELSE IF choice = Add Book (Librarian only) THEN

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CALL addBook

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ELSE IF choice = Remove Book (Librarian only) THEN

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CALL removeBook

&nbsp;&nbsp;&nbsp;&nbsp;END WHILE

END PROGRAM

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