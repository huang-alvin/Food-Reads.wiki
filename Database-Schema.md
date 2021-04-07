![image of schema](https://github.com/huang-alvin/Food-Reads/blob/main/resources/schema-final-no-bonus.png)

## Users
column name | data type | constraints
-----------|-------------|-----------
id | integer | not null, Primary Key
name | varchar | not null, unique
email | varchar | not null, unique
hashed-password | varchar | not null

* hasMany Reviews
* hasMany Comments



## Bookshelves
column name | data type | constraints
-----------|-------------|-----------
id | integer | not null, Primary Key
userId|integer|not null, Foreign Key
status| text | not null

* belongsTo Users
* belongsToMany Books through Shelves

## Shelves
column name | data type | constraints
-----------|-------------|-----------
id | integer | not null, Primary Key
bookId| integer| not null, Foreign Key
bookshelfId|integer| not null, Foreign Key
* hasMany Books
* belongsTo Bookshelves

## Books
column name | data type | constraints
-----------|-------------|-----------
id | integer | not null, Primary Key
name|varchar| not null
author|varchar|not null
publisher|varchar | not null
description| text| not null
pages|integer|not null
description| text | not null
date published | date | not null

* belongsToMany Bookshelves
* hasMany Reviews
* hasMany Comments



## Review
column name | data type | constraints
-----------|-------------|-----------
id | integer | not null, Primary Key
userId|integer|not null, Foreign Key
bookId|integer|not null, Foreign Key
rating|integer|not null

* belongsTo Users
* belongsTo Books

## Comments (BONUS)
column name | data type | constraints
-----------|-------------|-----------
id | integer | not null, Primary Key
userId|integer|not null, Foreign Key
bookId|integer|not null, Foreign Key
parentCommentId|integer|
comment | text | not null
date published | date | not null

* belongsTo Users
* belongsTo Books