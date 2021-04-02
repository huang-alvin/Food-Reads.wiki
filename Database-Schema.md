![image of schema](https://github.com/huang-alvin/Food-Reads/blob/main/resources/schema-final-no-bonus.png)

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
* hasMany Bookshelves


## Bookshelves
column name | data type | constraints
-----------|-------------|-----------
id | integer | not null, Primary Key
userId|integer|not null, Foreign Key
shelfId|integer|not null, Foreign Key
created-at|datetime | not null
updated-at | datetime| not null
* belongsTo Users
* hasMany Shelves

## Shelves
column name | data type | constraints
-----------|-------------|-----------
id | integer | not null, Primary Key
bookId| integer| not null, Foreign Key
bookshelfId|integer| not null, Foreign Key
status|varchar|not null
* belongsTo Books
* belongsTo Bookshelves

## Books
column name | data type | constraints
-----------|-------------|-----------
id | integer | not null, Primary Key
author|varchar|not null
publisher|varchar | not null
description| text| not null
pages|integer|not null
date published | date | not null
created-at|datetime | not null
updated-at | datetime| not null
* hasMany shelves
* manyToMany Bookshelves



## Review
column name | data type | constraints
-----------|-------------|-----------
id | integer | not null, Primary Key
userId|integer|not null, Foreign Key
bookId|integer|not null, Foreign Key
rating|integer|not null
created-at|datetime | not null
updated-at | datetime| not null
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
created-at|datetime | not null
updated-at | datetime| not null
* belongsTo Users
* belongsTo Books