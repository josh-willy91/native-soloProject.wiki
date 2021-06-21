| Table          | users     |                         |
|----------------|-----------|-------------------------|
| Column Name    | Data Type | Details                 |
| id             | int       | PK                      |
| firstName      | string    | not null                |
| lastName       | string    | not null                |
| username       | string    | unique, not null        |
| email          | string    | unique, not null, email |
| hashedPassword | string    | not null                |
| createdAt      | timestamp |                         |
| updatedAt      | timestamp |                         |

- rsvp userId references users table
- events hostId references users table
- userGroups userId references users table

***

| Table       | venues    |          |
|-------------|-----------|----------|
| Column Name | Data Type | Details  |
| id          | int       | PK       |
| name        | string    | not null |
| address     | string    |          |
| city        | string    | not null |
| state       | string    | not null |
| zipCode     | int       |          |
| lat         | decimal   | not null |
| lon         | decimal   | not null |
| createdAt   | timestamp |          |
| updatedAt   | timestamp |          |

- events venueId references venues table

***

| Table       | groups    |          |
|-------------|-----------|----------|
| Column Name | Data Type | Details  |
| id          | int       | PK       |
| type        | string    | not null |
| createdAt   | timestamp |          |
| updatedAt   | timestamp |          |

- userGroups groupId references groups table
- events categoryId references events table

***

| Table       | userGroups |          |
|-------------|------------|----------|
| Column Name | Data Type  | Details  |
| id          | int        | PK       |
| userId      | int        | not null |
| groupId     | int        | not null |
| createdAt   | timestamp  |          |
| updatedAt   | timestamp  |          |

- userGroups is a join table for users and groups
- users id references userGroups table
- groups id references userGroups table

***

| Table       | events    |          |
|-------------|-----------|----------|
| Column Name | Data Type | Details  |
| id          | int       | PK       |
| hostId      | int       | not null |
| venueId     | int       | not null |
| categoryId  | int       | not null |
| name        | string    | not null |
| date        | date      | not null |
| capacity    | int       | not null |
| createdAt   | timestamp |          |
| updatedAt   | timestamp |          |

- rsvps eventId references events table
- users id references events table
- venues id references events table
- groups id references events table

***

| Table       | rsvps     |          |
|-------------|-----------|----------|
| Column Name | Data Type | Details  |
| eventId     | int       | not null |
| userId      | int       | not null |
| createdAt   | timestamp |          |
| updatedAt   | timestamp |          |

- rsvps is a join table for users and events
- users id references rsvps table
- events id references rsvps table

