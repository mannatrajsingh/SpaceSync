# SpaceSync

SpaceSync is a web-based coworking space management and booking platform built using Spring Boot, Thymeleaf, MySQL, and JPA. The platform allows users to discover and book coworking spaces, vendors to manage their spaces, and administrators to oversee platform operations.

## Features

### User Features

* User registration and login
* Search coworking spaces
* Interactive map-based space discovery
* Book meeting rooms and desks
* View active and past bookings
* Manage profile information
* Leave reviews and ratings

### Vendor Features

* Register as a vendor
* Add and manage coworking spaces
* Edit space details
* View vendor dashboard
* Manage bookings and listings

### Admin Features

* Admin dashboard
* Amenity management
* Vendor verification
* Audit log monitoring
* Platform oversight

### Group Collaboration

* Create and manage groups
* Send and accept invitations
* Manage group memberships

## Tech Stack

### Backend

* Java 21
* Spring Boot
* Spring MVC
* Spring Data JPA
* Hibernate

### Frontend

* Thymeleaf
* HTML
* CSS
* JavaScript

### Database

* MySQL

## Project Structure

```text
src/
├── main/
│   ├── java/com/spacesync/
│   │   ├── controllers/
│   │   ├── models/
│   │   ├── repositories/
│   │   └── utils/
│   └── resources/
│       ├── templates/
│       └── application.properties
```

## Installation

### Clone Repository

```bash
git clone https://github.com/mannatrajsingh/SpaceSync.git
cd SpaceSync
```

### Configure Database

Update the database credentials in:

```properties
src/main/resources/application.properties
```

Example:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/spacesync
spring.datasource.username=root
spring.datasource.password=your_password
```

### Run the Application

Using Maven:

```bash
mvn spring-boot:run
```

Or:

```bash
mvn clean install
java -jar target/demo-0.0.1-SNAPSHOT.jar
```

## Database Setup

Execute the SQL scripts provided in:

```text
src/main/resources/triggers.sql
```

to create required database triggers and configurations.

## Screens Included

* Login & Registration
* User Profile
* Booking Management
* Search & Map View
* Vendor Dashboard
* Admin Dashboard
* Group Management

## Future Enhancements

* Online payment integration
* Recommendation system
* Real-time booking updates
* Email notifications
* Analytics dashboard
* Mobile application support

## Contributors

* Mannat Raj Singh

## License

This project is developed for educational and academic purposes.
