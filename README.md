# Java Problem Statements

A collection of five scenario-based Java programming solutions demonstrating object-oriented programming, exception handling, file handling, interfaces and multithreading.

## Problem statements

| No. | Problem statement | Core concepts |
| --- | --- | --- |
| 1 | [Bank Transaction Management](Bank-Transaction/) | Encapsulation, constructors, custom checked exceptions, multi-catch and Scanner. |
| 2 | [Library Book Record Management](Library-Book-Record-Management-System/) | Byte streams, file handling, exception handling, loops and switch statements. |
| 3 | [Smart Campus Resource and Energy Management](Smart-Campus-Resource-Management-System/) | Multiple interfaces, polymorphism, default methods, method overriding and instanceof. |
| 4 | [Employee Information Management](Employee-Information-Management-System/) | FileInputStream, FileOutputStream, exception handling and Scanner. |
| 5 | [Concurrent Environmental Monitoring](Environmental-Monitoring-System/) | Multithreading, Thread.sleep(), Thread.join(), interruption handling and Random. |

### 1. Bank Transaction Management

Design a console-based bank withdrawal system that validates transactions and reports account activity.

- Accept account details, initial balance and withdrawal limit.
- Reject non-positive withdrawals, insufficient balance and withdrawals above the limit using three custom exceptions.
- Update balance only after successful validation and display successful and failed transaction counts.

[View source code](Bank-Transaction/BankTransaction.java)

### 2. Library Book Record Management

Develop a file-based library system to store and retrieve book records.

- Record book ID, title, author and availability in `Library.txt`.
- Display all records, search by book ID and append new records.
- The Add option overwrites the existing file; use Append to retain existing records.

[View source code](Library-Book-Record-Management-System/LibraryManagement.java)

### 3. Smart Campus Resource and Energy Management

Model campus energy consumption, resource control and renewable energy savings using Java interfaces.

- Model classrooms, computer laboratories, EV charging stations and solar power units.
- Calculate operating costs and solar savings using predefined energy and tariff values.
- Demonstrate resource switching and resolve conflicting interface default methods.

[View source code](Smart-Campus-Resource-Management-System/SmartCampusResourceManagement.java)

### 4. Employee Information Management

Build a menu-driven system to maintain employee records using local text files.

- Store employee ID, name, designation and salary in `Employee.txt`.
- Read and append employee records using byte streams.
- The Write option overwrites existing records; use Append to preserve them.

[View source code](Employee-Information-Management-System/EmployeeManagement.java)

### 5. Concurrent Environmental Monitoring

Simulate concurrent environmental monitoring using independent Java threads.

- Generate simulated temperature, humidity and air-quality readings at 1, 2 and 3 second intervals respectively.
- Generate 10 readings per thread during normal execution and classify readings using program-defined thresholds.
- Display alerts and combine thread statistics after all threads finish.

[View source code](Environmental-Monitoring-System/EnvironmentalMonitoringSystemV2.java)

## Getting started

Install JDK 8 or later. No external libraries are required.

```bash
git clone https://github.com/sai-sujith-24/Problem-Statements.git
cd Problem-Statements/Bank-Transaction
javac BankTransaction.java
java BankTransaction
```

For other programs, enter the corresponding folder and compile and run the main class listed in its README. Run file-based programs from their own folders. These are educational console applications; environmental readings and campus energy values are simulated or predefined, not live sensor data.
