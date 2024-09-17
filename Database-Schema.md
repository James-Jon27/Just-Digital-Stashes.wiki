# Users
| Column name |  Data Type  |   Details     |
| :---:       |    :----:   |         :---: |
| id      | int       | PK, not null   |
| username  | string        | not null, unique     |
|email |string| not null, unique|
|first_name| string | not null|
|last_name| string||
|hashedPassword| string| not null|