# Pseudocode
## View Book
FUNCTION ViewBooks

&nbsp;&nbsp;&nbsp;&nbsp;FOR each book in library collection

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRINT title, author, status

&nbsp;&nbsp;&nbsp;&nbsp;END FOR

END FUNCTION
***
## Search book by title/author
FUNCTION SearchBook(keyword)

&nbsp;&nbsp;&nbsp;&nbsp;FOR each book in library collection

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;IF keyword == book title OR book author THEN

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRINT book details

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;END IF

&nbsp;&nbsp;&nbsp;&nbsp;END FOR

END FUNCTION