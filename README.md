# StudyRooms

## 1. Project Description

StudyRooms is a web application for managing and booking study spaces in university libraries.

The application allows students to search for available study spaces, make reservations for specific time periods, and manage their existing bookings.

Library staff can manage the available study spaces, their capacity, reservation data, and opening hours.

## 2. User Roles

### 2.1 Anonymous Visitor
A user who accesses the application without authentication.

### 2.2 Student
A registered user who can make and manage study space reservations.

### 2.3 Library Staff
An authorized user responsible for managing study spaces and monitoring their usage.

## 3. Main Features

- Study space availability management.
- Reservation creation and cancellation.
- Capacity-based booking to prevent overbooking.
- Reservation history and management.
- Operating hours and space closure management.
- No-show tracking (proposed extension).
- Occupancy statistics.
- Consistent validation across the application's interfaces.

## 4. User Permissions

| Functionality | Anonymous Visitor | Student | Library Staff |
|---|:---:|:---:|:---:|
| Register an account | Yes | No | No |
| Log in / Log out | No | Yes | Yes |
| View available study spaces | Yes | Yes | Yes |
| Create reservations | No | Yes | No |
| View personal reservations | No | Yes | No |
| Cancel own upcoming reservations | No | Yes | No |
| Cancel any reservation when necessary | No | No | Yes |
| Add and manage study spaces | No | No | Yes |
| Manage capacity and opening hours | No | No | Yes |
| Temporarily close study spaces | No | No | Yes |
| Mark student no-shows | No | No | Yes |
| View occupancy statistics | No | No | Yes |

## 5. Use Cases

- UC-01 – Register Account
- UC-02 – Log In
- UC-03 – Log Out
- UC-04 – Browse Study Spaces
- UC-05 – View Availability Calendar
- UC-06 – Create Reservation
- UC-07 – Cancel Reservation
- UC-08 – View Reservation History
- UC-09 – Manage Study Spaces
- UC-10 – Manage Capacity and Opening Hours
- UC-11 – Cancel Reservation in Special Cases
- UC-12 – View Occupancy Statistics
- UC-13 – Mark No-Show (Proposed Extension)

## 6. System Architecture
The following diagram illustrates the main components of the StudyRooms application and their communication.

```text
+--------------------------+
|      Browser Client      |
|    Thymeleaf MVC UI      |
+------------+-------------+
             |
             | HTTP
             v
+--------------------------+
|  StudyRooms Application  |
|      Spring Boot         |
|                          |
|  - MVC Controllers       |
|  - REST Controllers      |
|  - Services              |
|  - Repositories          |
|  - Spring Security       |
+------------+-------------+
             |
             | JDBC
             v
+--------------------------+
|       PostgreSQL         |
|        Database          |
+--------------------------+

             |
             | HTTP / REST
             v
+--------------------------+
|    External Service      |
|  - GET / POST requests   |
|  - Authentication        |
|  - Timeout / Error       |
|    Handling              |
+--------------------------+
```
