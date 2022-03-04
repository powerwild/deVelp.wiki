![image](https://user-images.githubusercontent.com/83300311/156662936-59aaf7fc-fc0a-4bc6-8c8c-88422d878e30.png)

# Users
| column name    | data type      |  details         |
|----------------|----------------|------------------|
| id             | integer        | not null, PK     |
| username       | string(25)     | not null, unique |
| email          | string(255)    | not null, unique |
| hashed_password | binary string  | not null         |
| createdAt      | datetime       | not null         |
| updatedAt      | datetime       | not null         |


# Developers
| column name | data type |  details               |
|-------------|-----------|------------------------|
| id          | integer   | not null, PK           |
| name        | string    | not null               |
| icon        | string    | not null               |
| bio         | text      | not null               |
| userId      | integer   | not null, FK(User)     |
| city        | string    | not null               |
| state       | string    | not null               |
| createdAt   | datetime  | not null               |
| updatedAt   | datetime  | not null               |


# Reviews
| column name | data type |  details               |
|-------------|-----------|------------------------|
| id          | integer   | not null, PK           |
| body        | text      | not null               |
| userId      | integer   | not null, FK(User)     |
| developerId | integer   | not null, FK(Developer)|
| rating      | integer   | not null               |
| createdAt   | datetime  | not null               |
| updatedAt   | datetime  | not null               |


# Skills
| column name | data type |  details               |
|-------------|-----------|------------------------|
| id          | integer   | not null, PK           |
| name        | text      | not null               |
| createdAt   | datetime  | not null               |
| updatedAt   | datetime  | not null               |

# DevSkills
| column name | data type |  details                   |
|-------------|-----------|----------------------------|
| developerId | integer   | not null, PK, FK(Developer |
| skillId     | integer   | not null, PK, FK(Skill)    |
| createdAt   | datetime  | not null                   |
| updatedAt   | datetime  | not null                   |