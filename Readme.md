🚗 Car Rental System (Java OOPs Project)
📌 Overview

This is a simple Object-Oriented Programming (OOPs) based project in Java that simulates a real-life Car Rental System.
It allows users to rent cars, return cars, and calculate rental costs. The project demonstrates the use of OOP concepts like Encapsulation, Abstraction, and Composition.

🎯 Features

✅ Add multiple cars with different brands, models, and rental prices.

✅ Rent a car for a specified number of days.

✅ Automatically calculates total rental cost based on base price/day.

✅ Manage customers who rent cars.

✅ Return cars and update availability.

✅ Console-based menu-driven system.

🛠️ OOP Concepts Used

Class & Objects → Car, Customer, Rental, and CarRentalSystem represent real-world entities.

Encapsulation → Private fields with public getters/setters to protect data.

Abstraction → User interacts with the system via simple menu without internal details.

Composition → CarRentalSystem contains Car, Customer, and Rental objects.

📂 Project Structure
Project/
│
├── Car.java              # Car entity with rental logic
├── Customer.java         # Customer entity
├── Rental.java           # Rental details linking Car & Customer
├── CarRentalSystem.java  # Main system managing cars & rentals
├── Main.java             # Entry point of the program

▶️ How to Run

Clone or download this repository.

Open the project in any IDE (IntelliJ IDEA / Eclipse / VS Code) or compile via terminal.

Run the Main.java file.

Follow the console menu to:

Rent a car

Return a car

Exit the system

🖥️ Sample Run
===== Car Rental System =====
1. Rent a Car
2. Return a Car
3. Exit
   Enter your choice: 1

== Rent a Car ==
Enter your name: John

Available Cars:
C001 - Toyota Camry
C002 - Honda Accord
C003 - Mahindra Thar

Enter the car ID you want to rent: C003
Enter the number of days for rental: 3

== Rental Information ==
Customer ID: CUS1
Customer Name: John
Car: Mahindra Thar
Rental Days: 3
Total Price: $450.00

Confirm rental (Y/N): Y
Car rented successfully.

📖 Example Cars in System

Toyota Camry → $60/day

Honda Accord → $70/day

Mahindra Thar → $150/day

🚀 Future Enhancements

Add file/database support for storing rental history.

Add search and filter options for cars.

Implement different car categories (SUV, Sedan, Hatchback).

Add payment simulation.

👨‍💻 Author

Developed by PK as an OOPs-based Java project.