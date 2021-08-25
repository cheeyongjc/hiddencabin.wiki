## Cabins
Any user can `GET` a Cabin from the database:
| Path | HTTP Verb | Description |
| ----------- | --------- | ------- |
| /api/cabins | `GET` | request all Cabin collections | 
| /api/cabins/:id | `GET` | request a single recipe by id|

A logged in user can `POST`, `PUT`, `DELETE` Cabins belonging to that user:
| Path | HTTP Verb | Description |
| ----------- | --------- | ------- |
| /api/cabins | `POST` | create a new Cabin posting |
| /api/cabins/:id | `PUT` | edit the Cabin with id | 
| /api/cabins/:id | `DELETE` | delete the Cabin with id |

## Bookings
A logged in user can `GET` their own bookings from the database:
| Path | HTTP Verb | Description |
| ----------- | --------- | ------- |
| /api/bookings/:id | `GET` | request single Booking with id |
| /api/bookings/users/:id | `GET` | request all Bookings for the user with id

A logged in user can `POST`, `PUT`, `DELETE` Bookings belonging to that user:
| Path | HTTP Verb | Description |
| ----------- | --------- | ------- |
| /api/bookings | `POST` | create a new Booking |
| /api/bookings/users/:id | `PUT` | update a Booking |
| /api/bookings/users/:id | `DELETE` | delete a Booking |

## Reviews
A logged in user can `GET` any comments from the database:
| Path | HTTP Verb | Description |
| ----------- | --------- | ------- |
| /api/reviews | `GET` | request all reviews |
| /api/reviews/cabins/:id | `GET` | request all reviews for a Cabin |
| /api/reviews/:id | `GET` | request a review with id |

A logged in user can `POST`, `PUT`, `DELETE` a Review belonging to that user:
| Path | HTTP Verb | Description |
| ----------- | --------- | ------- |
| /api/reviews/cabins/:id | `POST` | create a new Review |
| /api/reviews/:id | `PUT` | update a Review | 
| /api/reviews/:id | `DELETE` | delete a Review |

## Users
A logged in user can view their profile:
| Path | HTTP Verb | Description |
| ----------- | --------- | ------- |
| /api/users/:id| `GET` | request a user profile | 
