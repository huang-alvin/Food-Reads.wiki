![image of schema](https://github.com/huang-alvin/Food-Reads/blob/main/resources/food-reads-schema.png)

## Users
column name | data type | constraints
-----------|-------------|-----------
id | integer | not null, Primary Key
username | varchar | not null, unique
email | varchar | not null, unique
hashed-password | varchar | not null
created-at|datetime | not null
updated-at | datetime| not null
* hasMany Reviews
* hasMany Comments
* hasMany userBooks
* hasOne Bookshelf



## Bookshelf
column name | data type | constraints
-----------|-------------|-----------
id | integer | not null, Primary Key
userId|integer|not null, Foreign Key
created-at|datetime | not null
updated-at | datetime| not null
* belongsTo Users
* hasMany Shelves

## Shelves
column name | data type | constraints
-----------|-------------|-----------
id | integer | not null, Primary Key
bookshelfId|integer|not null, Foreign Key
status|varchar|not null
created-at|datetime | not null
updated-at | datetime| not null
* belongsTo Bookshelves
* hasMany userBooks

## userBooks
column name | data type | constraints
-----------|-------------|-----------
id | integer | not null, Primary Key
shelfId|integer|not null, Foreign Key
bookId|integer|not null, Foreign Key
userId|integer|not null, Foreign Key
created-at|datetime | not null
updated-at | datetime| not null
* belongsTo Shelves
* belongsTo Books
* belongsTo Users

## Books
column name | data type | constraints
-----------|-------------|-----------
id | integer | not null, Primary Key
author|varchar|not null
publisher|varchar | not null
pages|integer|not null
date published | date | not null
created-at|datetime | not null
updated-at | datetime| not null
* hasMany userBooks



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
bookId|integer|not null, Foreign Key
parentCommentId|integer|
comment | text | not null
date published | date | not null
created-at|datetime | not null
updated-at | datetime| not null
* belongsTo Users
* belongsTo Books