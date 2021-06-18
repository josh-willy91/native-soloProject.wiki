| users          |           |                         |
|----------------|-----------|-------------------------|
| field          | type      | constraints             |
| id             | int       | PK                      |
| firstName      | string    | not null                |
| lastName       | string    | not null                |
| userName       | varchar   | unique, not null        |
| email          | varchar   | unique, not null, email |
| hashedPassword | varchar   | not null                |
| createdAt      | timestamp |                         |
| updatedAt      | timestamp |                         |



