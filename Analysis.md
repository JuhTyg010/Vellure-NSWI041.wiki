This page contains the analysis for the project

# Functional Requirements

## Actors
- User - A person who wants to get some service provided by a business
- Business - An entity that provides a service

## User Stories
See the list of all the user stories [here](https://github.com/JuhTyg010/Vellure-NSWI041/issues?q=label%3A%22user%20story%22%20).

## Use Cases
See the list of all the use cases [here](https://github.com/JuhTyg010/Vellure-NSWI041/issues?q=label%3A%22use%20case%22).

The use case diagram:
![Use case diagram](https://raw.githubusercontent.com/JuhTyg010/Vellure-NSWI041/refs/heads/main/uml/uml-usecase-diagram.png)

# Domain Model
![image](https://raw.githubusercontent.com/JuhTyg010/Vellure-NSWI041/main/uml/uml-class-diagram.png)
[See the source code](https://github.com/JuhTyg010/Vellure-NSWI041/blob/main/uml/uml-class-diagram.plantuml)

## Classes

### User 
A person that can book services provided by businesses

### Registered User
A user that has an account on our platform and stored preferences

### Business
A company that provides services for users

### Service
A activity that is provided by the business and can be booked by a user

### Service Booking
A confirmed commitment by a user to get a service provided by a business

### Service Review
A feedback entry that describes a user's experience after getting a service

### Service Category
A specification of a service that allows user to selected a service he need

### Business Performance Stats
An analytical data that specifies of how good is business doing on our platform

### Time Slot
A scheduled period that specifies a possible planned time for a service in the calendar

### Payment Method
A method of payment that specifies a way how user pays for his service