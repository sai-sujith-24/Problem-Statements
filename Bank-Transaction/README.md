# Bank Transaction Management

## Problem statement

Design a console-based bank withdrawal system that validates transactions and reports account activity.

## Functionality

- Accept account details, initial balance and withdrawal limit.
- Reject non-positive withdrawals, insufficient balance and withdrawals above the limit using three custom exceptions.
- Update balance only after successful validation and display successful and failed transaction counts.

## Java concepts

Encapsulation, constructors, custom checked exceptions, multi-catch and Scanner.

## How to run

From this directory, using JDK 8 or later:

```bash
javac BankTransaction.java
java BankTransaction
```

## Source file

[BankTransaction.java](BankTransaction.java)
