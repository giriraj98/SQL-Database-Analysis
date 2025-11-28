# SQL-Database-Analysis
## 📌 Overview

The AirlineDB system models the full journey of an airline customer—from booking a ticket to receiving a boarding pass.
A single booking may include multiple passengers, and each passenger receives a unique ticket. Tickets may contain one or more flight segments (for connecting or round-trip flights), and passengers can only check in for flights included in their ticket.

The database also maintains aircraft models, seat configurations, airport data, and safeguards to prevent duplicate seat assignments.

## ✨ Key Features

Multi-Passenger Bookings
One booking can issue several tickets, one per passenger.

Detailed Ticket Structure
Each ticket stores passenger details and links to one or more flight segments.

Connecting & Round-Trip Flights Support
Single ticket can include multiple flight segments.

Realistic Flight Management
Flights share flight numbers but differ by departure dates.

Boarding Pass Validation
Boarding passes can be issued only for flights that exist in the ticket’s flight segments.

Unique Seat Allocation
Ensures no two passengers are assigned the same seat on a flight.

Aircraft & Seat Configuration
Aircraft models define seat layouts and fare classes.

## 🗂️ Database Entities

• The database includes:

• Bookings

•Tickets

•Ticket_Flights

• Flights

• Airports_Data

• Aircrafts_Data

• Seats

• Boarding_Passes

These entities are linked to represent the entire airline journey—from purchase to boarding.

## 🛠️ Technologies Used

Although the PDF does not explicitly mention technologies, the design aligns with:

• Database

• SQL-based RDBMS (PostgreSQL / MySQL / SQL Server)

• Data Modeling

• ER Diagramming tools (draw.io, Lucidchart, ERDPlus)

• Application-Level Logic

• Optional triggers or application validations for:

• Seat consistency verification

• Boarding-pass assignment rules

•AirlineDB

## 🧾 Conclusion

AirlineDB provides a comprehensive and realistic relational structure for airline operations.
Its design ensures:

Data integrity across bookings, tickets, flights, and aircraft

Support for complex flight scenarios

Prevention of invalid seat or boarding operations

This makes AirlineDB suitable for academic learning, airline system simulations, backend development, and data analysis.
