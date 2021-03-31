## Users
column name | data type | constraints
-----------|-------------|-----------
id | integer | not null, Primary Key
username | varchar | not null, unique
email | varchar | not null, unique
hashed password | varchar | not null
created-at|datetime | not null
updated-at | datetime| not null



## Bookshelf
column name | data type | constraints
-----------|-------------|-----------
id | integer | not null, Primary Key
userId|integer|not null, Foreign Key
created-at|datetime | not null
updated-at | datetime| not null
* BelongsTo Users

## Shelves
column name | data type | constraints
-----------|-------------|-----------
id | integer | not null, Primary Key
userId|integer|not null, Foreign Key
bookId| integer| not null, Foreign Key
status|varchar|not null
created-at|datetime | not null
updated-at | datetime| not null
* BelongsTo Bookshelves


## Books
column name | data type | constraints
-----------|-------------|-----------
id | integer | not null, Primary Key
bookshelfId|integer|not null, Foreign Key
author|varchar|not null
publisher|varchar | not null
pages|integer|not null
date published | date | not null
created-at|datetime | not null
updated-at | datetime| not null
*ManytoMany with Shelves

## Review
column name | data type | constraints
-----------|-------------|-----------
id | integer | not null, Primary Key
userId|integer|not null, Foreign Key
bookId|integer|not null, Foreign Key
rating|integer|not null
comment | text | 
date published | date | not null
created-at|datetime | not null
updated-at | datetime| not null
* belongsTo Users
* belongsTo Books

## Comments (bonus)
column name | data type | constraints
-----------|-------------|-----------
id | integer | not null, Primary Key
userId|integer|not null, Foreign Key
bookId|integer|not null
parentCommentId|integer|
comment | text | not null
date published | date | not null
created-at|datetime | not null
updated-at | datetime| not null
* belongsTo Users
* belongsTo Books