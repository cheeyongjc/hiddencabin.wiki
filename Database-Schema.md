# Database Schema

## Users 
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| email | string | NOT NULL, unique | |
| firstName | string | NOT NULL | |
| lastName | string | NOT NULL | |
| hashed_password | string | NOT NULL | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |

Associations
 * a `User` has many `Cabins`
 * a `User` has many `Bookings`
 * a `User` has many `Reviews`

## Cabins
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| hostId | integer | NOT NULL | FK |
| name | string | NOT NULL | |
| price | integer | NOT NULL | |
| guests | integer | NOT NULL | |
| beds | integer | NOT NULL | |
| description| text| NOT NULL | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |

Associations
 * `Cabins` has many `Bookings`
 * `Cabins` has many `Reviews`
 * `Cabins` belongs to `Users`

## Bookings
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| userId | integer | NOT NULL | FK |
| cabinId | integer | NOT NULL | FK |
| checkin | date | NOT NULL | |
| checkout | date | NOT NULL | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |

Associations
 * `Bookings` belongs to `Users`
 * `Bookings` belongs to `Cabins`

## Reviewss
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| userId | integer | NOT NULL | FK |
| cabinId | integer | NOT NULL | FK |
| comment | text | NOT NULL | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |

Associations
 * `Reviews` belongs to `Users`
 * `Reviews` belongs to `Cabins`