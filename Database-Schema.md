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


# Developers
| column name | data type |  details               |
|-------------|-----------|------------------------|
| id          | integer   | not null, PK           |
| name        | string(100)    | not null, unique               |
| icon        | string(100)    | not null               |
| bio        | integer      | not null               |
| userId      | integer   | not null     |
| city       | string    | not null               |
| state | string | not null |
| createdAt   | datetime  | not null               |
| updatedAt   | datetime  | not null               |


# reviews
| column name | data type |  details               |
|-------------|-----------|------------------------|
| id          | integer   | not null, PK           |
| body        | text      | not null               |
| userId      | integer   | not null, FK(User)     |
| developerId | integer   | not null, FK(Developer)|
|rating | integer | not null |
| createdAt   | datetime  | not null               |
| updatedAt   | datetime  | not null               |


# devSkills
| column name | data type |  details               |
|-------------|-----------|------------------------|
| developerId          | integer   | not null, PK, FK(developer)          |
| skillId       | integer      | not null, PK, FK(skills)              |
| createdAt   | datetime  | not null               |
| updatedAt   | datetime  | not null               |

# skills
| column name | data type | details |
|------------| -----------| ------------|
| id | integer | not null, PK |
|name | text| | not null |
|createdAt | dateTime | not null |
|updatedAt | dateTime | not null |
