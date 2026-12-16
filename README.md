# 🚌 Bus Ticket Reservation System

A console-based **Bus Ticket Reservation System** developed using the C programming language as our first programming project.

This project demonstrates how fundamental programming concepts can be applied to a practical reservation-management problem. It allows users to manage ticket bookings, passenger information, journeys, seat availability, and fare calculations.

## ✨ Features

- 🎫 Ticket Booking – Create new passenger reservations.
- ❌ Ticket Cancellation – Cancel existing reservations.
- ✏️ Ticket Updates – Modify passenger and journey information.
- 🔍 Ticket Search – Search reservations by ticket ID or passenger name.
- 💺 Seat Management – View available seats and prevent overlapping seat reservations.
- 🚌 Route Selection – Travel between six available cities in either direction.
- 📏 Distance & Duration – Calculate journey distance and estimated travel duration.
- 💰 Fare Calculation – Calculate ticket fares based on journey distance.
- 🎁 Age-Based Discounts – Apply applicable passenger discounts.
- 📋 Ticket Records – Display all saved reservations.
- 💾 File Handling – Save and retrieve booking records using CSV files.

## 🛠️ Technologies & Concepts

**Language:** C

**Concepts Used:**
- Structures (`struct`)
- Functions and Function Prototypes
- Arrays
- Pointers
- Conditional Statements
- Loops
- String Handling
- Input Validation
- File Handling
- Problem Solving

## 🚌 Available Routes

The system supports journeys between the following cities:

Karachi → Hyderabad → Sukkur → Multan → Lahore → Islamabad

Passengers can select any two different cities along this route, in either direction.

**Available Departure Slots:**
- 09:00 AM
- 02:00 PM
- 08:00 PM

**Seat Capacity:** 40 seats per bus.

## 💰 Fare & Discount System

- Base Fare: Rs. 20 per kilometre.
- Average Bus Speed: 75 km/h.
- Children aged 12 or below: 50% discount.
- Senior passengers aged 60 or above: 30% discount.
- Other passengers: Standard fare.

## ⚙️ Getting Started

### Requirements

- GCC Compiler
- VS Code or any C-compatible development environment.

### 1. Clone the Repository

```bash
git clone https://github.com/Ayan-Athar/bus-ticket-reservation-system.git
```

### 2. Navigate to the Project Folder

```bash
cd bus-ticket-reservation-system
```

### 3. Compile the Program

```bash
gcc base.c -o bus_reservation
```

### 4. Run the Program

**Windows:**

```bash
.\bus_reservation.exe
```

**Linux / macOS:**

```bash
./bus_reservation
```

## 💾 Data Storage

The application uses a local CSV file named `tickets.csv` to store and retrieve reservation records.

The file is generated and updated locally while using the application. Personal passenger information should not be committed to the public repository.

## 🎓 Learning Experience

This project provided practical experience in applying C programming fundamentals, working with structures, managing records, implementing file operations, validating user input, and developing logical solutions through teamwork.

## 🔮 Future Improvements

- Improved user interface.
- Enhanced data validation and error handling.
- More routes and journey options.
- Improved reservation management.

---

**Developed as a collaborative academic project.**

*Our first programming project and an important step in our learning journey.* 🚀
