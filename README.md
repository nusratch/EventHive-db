# EventHive — Database Design & SQL Queries

## Project Overview

EventHive is a PostgreSQL database project for managing events and ticket bookings.

The database stores users, events, and bookings. It also includes SQL queries to check booking history, find events with no bookings, find available tech events, and calculate ticket sales and revenue.

## Design Considerations

- The database has three tables: `users`, `events`, and `bookings`.
- Primary keys are used to identify each record.
- Foreign keys connect the related tables.
- Users can be either `attendee` or `organizer`.
- A booking can be `confirmed` or `cancelled`.
- Events must have at least one seat.
- Available seats cannot be less than 0 or greater than total seats.
- Event price cannot be negative.
- Cancelled bookings are kept for booking history but are not counted in sales or revenue.
- The booking price is saved at the time of booking.
- Passwords are stored as hashed values.
- Each table has `created_at` and `updated_at` fields.

## Database Tables

### Users

Stores user information.

- `id` — Primary Key
- `name`
- `email` — Unique
- `password`
- `role`
- `created_at`
- `updated_at`

### Events

Stores event information.

- `id` — Primary Key
- `title`
- `description`
- `category`
- `date`
- `location`
- `total_seats`
- `available_seats`
- `price`
- `organizer_id` — Foreign Key
- `created_at`
- `updated_at`

### Bookings

Stores ticket booking information.

- `id` — Primary Key
- `event_id` — Foreign Key
- `attendee_id` — Foreign Key
- `tickets_booked`
- `total_price`
- `status`
- `created_at`
- `updated_at`

## Table Relationships

- One user can organize many events. `1:N`
- One user can make many bookings. `1:N`
- One event can have many bookings. `1:N`
- Users and events have an `M:N` relationship through the `bookings` table.

## ERD

https://drive.google.com/file/d/1PvKfJW6NDT6uQ2ROg3IkFtmj7cm8oMxI/view?usp=sharing

## Queries Explanation

### Query 1: Booking History

Uses `INNER JOIN` to get booking information along with the user and event details. It also includes cancelled bookings.

### Query 2: Events with No Booking History

Uses `NOT EXISTS` to find events that have never received a booking.

### Query 3: Available Tech Events

Uses `WHERE` and `AND` to find tech events that have available seats and start from the required date and time.

### Query 4: Ticket Sales and Revenue

Uses `GROUP BY`, `HAVING`, `COUNT`, and `SUM` to find events with more than two confirmed bookings and calculate tickets sold and revenue.

## Key Features

- User and event management
- Ticket booking
- Booking cancellation
- Seat availability
- Booking history
- Ticket sales and revenue calculation
- SQL joins, filtering, grouping, and aggregate functions

## Technologies

- PostgreSQL
- SQL

## Viva Video

Please Check my submission

## Conclusion

EventHive is a simple event management database built with PostgreSQL. It shows how users, events, and bookings can be connected and how SQL can be used to get useful information from the database.