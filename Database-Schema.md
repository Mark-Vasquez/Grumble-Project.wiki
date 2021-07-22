## `users`
| column name    | data type     | details                   |
|----------------|---------------|---------------------------|
| id             | integer       | not null, primary key     |
| userName       | string        | not null, unique          |
| email          | string        | not null, unique, indexed |
| hashedPassword | binary string | not null                  |
| createdAt      | date          | not null                  |
| updatedAt      | date          | not null                  |

## `reviews`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| businessId  | integer   | not null, foreign key |
| rating      | integer   | not null              |
| answer      | text      | not null              |
| createdAt   | date      | not null              |
| updatedAt   | date      | not null              |
* `userId` references `users` table
* `businessId` references `business` table

## `business`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| description | string    | not null              |
| address     | string    | not null              |
| city        | string    | not null              |
| state       | string    | not null              |
| zipCode     | string    | not null              |
| lat         | decimal   |                       |
| lng         | decimal   |                       |
| createdAt   | date      | not null              |
| updatedAt   | date      | not null              |

## `images`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| reviewId    | integer   | not null, foreign key |
| imageURL    | string    | not null              |
| caption     | string    |                       |
| createdAt   | date      | not null              |
| updatedAt   | date      | not null              |
* `reviewId` references `reviews` table

![](https://github.com/Mark-Vasquez/Grumble-Project/blob/main/wiki_images/Screen%20Shot%202021-07-19%20at%208.30.25%20AM.png)