| Table          | users     |                         |
|----------------|-----------|-------------------------|
| Column Name    | Data Type | Details                 |
| id             | int       | PK                      |
| firstName      | string    | not null                |
| lastName       | string    | not null                |
| userName       | varchar   | unique, not null        |
| email          | varchar   | unique, not null, email |
| hashedPassword | varchar   | not null                |
| createdAt      | timestamp |                         |
| updatedAt      | timestamp |                         |

- movie_id references movies table
- collection_id references collections table
- review_id references reviews table

***

| Table       | venues    |          |
|-------------|-----------|----------|
| Column Name | Data Type | Details  |
| id          | int       | PK       |
| name        | varchar   | not null |
| address     | varchar   |          |
| city        | string    | not null |
| state       | string    | not null |
| zipCode     | varchar   |          |
| lat         | decimal   | not null |
| lon         | decimal   | not null |
| createdAt   | timestamp |          |
| updatedAt   | timestamp |          |



***

| Table       | userGroups |          |
|-------------|------------|----------|
| Column Name | Data Type  | Details  |
| id          | int        | PK       |
| userId      | int        | not null |
| groupId     | int        | not null |
| createdAt   | timestamp  |          |
| updatedAt   | timestamp  |          |


***

| Table       | groups    |          |
|-------------|-----------|----------|
| Column Name | Data Type | Details  |
| id          | int       | PK       |
| type        | varchar   | not null |
| createdAt   | timestamp |          |
| updatedAt   | timestamp |          |

***

| Table       | rsvps     |          |
|-------------|-----------|----------|
| Column Name | Data Type | Details  |
| eventId     | int       | not null |
| userId      | int       | not null |
| createdAt   | timestamp |          |
| updatedAt   | timestamp |          |

***

| Table       | events    |          |
|-------------|-----------|----------|
| Column Name | Data Type | Details  |
| id          | int       | PK       |
| hostId      | int       | not null |
| venueId     | int       | not null |
| categoryId  | int       | not null |
| name        | string    | not null |
| date        | datetime  | not null |
| capacity    | int       | not null |
| createdAt   | timestamp |          |
| updatedAt   | timestamp |          |




