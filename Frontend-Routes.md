# User-Facing Routes

## '/'
Displays splash page with a login and sign-up form at the top.
* GET /
* POST /
  * Posts the new user information if they choose to sign-up
  * Posts the demo user information if they choose to use the demo user instead
  * Verifies the login credentials if they choose to login

## '/login'
This page displays a login form
* GET /login
* POST /login
  * Verifies the login credentials 

## '/sign-up'
This page displays a sign-up form
* GET /sign-up
* POST /sign-up
  * Posts the new user information as well as creates three default bookshelves for them.

## '/home'
This page displays a homepage
* GET /home
  * Displays the user's bookshelf as well as some new books.

# '/bookshelf'
This page displays a list of shelves as well as all books in those shelves
* GET /bookshelf

# '/bookshelf/:id(\\d+)'
This page displays a shelf in a bookshelf
* GET /bookshelf/:id(\\d+)
* POST /bookshelf/:id(\\d+)
  * This post route deletes a book from a shelf

# '/bookshelf/shelves'
This is the list of all the shelves in a bookshelf with the capability of deleting/creating a bookshelf
* GET /bookshelf/shelves
* POST /bookshelf/shelves

# '/bookshelf/delete/shelf/:id(\\d+)'
This is a confirmation page for deleting a bookshelf
* GET /bookshelf/delete/shelf/74
* POST /bookshelf/delete/shelf/74
  * Posts the shelf delete

# '/books/:id(\\d+)'
This is a page for each book with the corresponding ID
* GET /books/:id(\\d+)
  * This get route acquires:
    * Book cover
    * Book rating
    * Book description
    * Book title
    * Book author
    * Published date
    * Comments/reviews

* POST /books/:id(\\d+)
  * This post route posts any new comments, rating, or if it was added to a new shelf.

