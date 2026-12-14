# 🏥 Hospital Management System

A command-line Hospital Management System built with **Java**, **JDBC** and **MySQL**. It handles patient registration, doctor listings and appointment booking with per-day doctor availability checks.

## Features

- Register patients (name, age, gender)
- View all patients and doctors
- Book appointments by patient ID, doctor ID and date (`YYYY-MM-DD`)
- Availability check: a doctor can have only one appointment per date
- Existence validation for both patient and doctor before booking
- Parameterized queries (`PreparedStatement`) for all database access

## Tech Stack

| Layer      | Technology                           |
|------------|--------------------------------------|
| Language   | Java                                 |
| Database   | MySQL 8.x                            |
| Connectivity | JDBC, MySQL Connector/J 8.1.0      |
| IDE        | IntelliJ IDEA (project files included) |

## Project Structure

```
src/HospitalManagementSystem/
├── HospitalManagementSystem.java   # Entry point, menu loop, appointment booking
├── Patient.java                    # Add/view/lookup patients
└── Doctor.java                     # View/lookup doctors
```

## Database Schema

```sql
CREATE DATABASE hospital;
USE hospital;

CREATE TABLE patients (
    id     INT AUTO_INCREMENT PRIMARY KEY,
    name   VARCHAR(100) NOT NULL,
    age    INT NOT NULL,
    gender VARCHAR(10) NOT NULL
);

CREATE TABLE doctors (
    id             INT AUTO_INCREMENT PRIMARY KEY,
    name           VARCHAR(100) NOT NULL,
    specialization VARCHAR(100) NOT NULL
);

CREATE TABLE appointments (
    id               INT AUTO_INCREMENT PRIMARY KEY,
    patient_id       INT NOT NULL,
    doctor_id        INT NOT NULL,
    appointment_date DATE NOT NULL,
    FOREIGN KEY (patient_id) REFERENCES patients(id),
    FOREIGN KEY (doctor_id)  REFERENCES doctors(id)
);

-- Sample doctors
INSERT INTO doctors (name, specialization) VALUES
  ('Dr. Anil Sharma', 'Cardiologist'),
  ('Dr. Priya Nair',  'Neurologist'),
  ('Dr. Rahul Mehta', 'Orthopedic');
```

## Setup

**Prerequisites:** JDK 17+, MySQL Server 8.x, [MySQL Connector/J 8.1.0](https://dev.mysql.com/downloads/connector/j/)

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/Hospital-Management-System.git
   cd Hospital-Management-System
   ```

2. **Create the database** by running the schema above in MySQL.

3. **Configure the connection** in `HospitalManagementSystem.java`:
   ```java
   private static final String url      = "jdbc:mysql://localhost:3306/hospital";
   private static final String username = "root";
   private static final String password = "<your-password>";
   ```

4. **Compile and run** with the Connector/J jar on the classpath:
   ```bash
   javac -cp ".:mysql-connector-j-8.1.0.jar" -d out src/HospitalManagementSystem/*.java
   java  -cp "out:mysql-connector-j-8.1.0.jar" HospitalManagementSystem.HospitalManagementSystem
   ```
   On Windows, use `;` instead of `:` in the classpath.

   Or open the project in IntelliJ IDEA, add the Connector/J jar as a library and run `HospitalManagementSystem`.