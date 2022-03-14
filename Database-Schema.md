![image](https://user-images.githubusercontent.com/83300311/158275819-10833e15-f61d-4c4f-ad49-7e11a39c3c59.png)
# Users
| column name    | data type      |  details         |
|----------------|----------------|------------------|
| id             | integer        | not null, PK     |
| username       | string(50)     | not null, unique |
| email          | string(100)    | not null, unique |
| hashed_password | binary string  | not null         |
| createdAt      | datetime       | not null         |
| updatedAt      | datetime       | not null         |


# Event
| column name | data type |  details               |
|-------------|-----------|------------------------|
| id          | integer   | not null, PK           |
| eventName        | string(100)    | not null, unique               |
| location        | string(100)    | not null               |
| length         | integer      | not null               |
| startTime      | dateTime   | not null     |
| description        | text    | not null               |
| createdAt   | datetime  | not null               |
| updatedAt   | datetime  | not null               |


# Comments
| column name | data type |  details               |
|-------------|-----------|------------------------|
| id          | integer   | not null, PK           |
| body        | text      | not null               |
| userId      | integer   | not null, FK(User)     |
| eventId | integer   | not null, FK(Developer)|
| createdAt   | datetime  | not null               |
| updatedAt   | datetime  | not null               |


# Attending
| column name | data type |  details               |
|-------------|-----------|------------------------|
| userId          | integer   | not null, PK, FK(user)          |
| eventId       | integer      | not null, PK, FK(event)              |
| createdAt   | datetime  | not null               |
| updatedAt   | datetime  | not null               |
