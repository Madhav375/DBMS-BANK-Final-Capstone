# Nexora Bank Management System

Deployment link of project: https://bank-frontend2-one.vercel.app/

## About the Project

Nexora Bank Management System is a database-driven banking application developed as a DBMS capstone project. It provides a centralized platform for managing customers, branches, accounts, transactions, loans and banking records.

The system is designed to organize banking data efficiently, provide an employee-based interface for managing operations, and maintain records of important activities through an audit log.

## Problem Statement

Traditional banking record management can become complex when customer information, accounts, loans and transactions are handled across disconnected systems. This can result in data inconsistencies, difficulty in tracking records and inefficient management.

Nexora Bank aims to address these challenges by providing a structured database-backed system that centralizes banking information, simplifies record management and supports organized banking operations.

## Features

- Dashboard for an overview of banking data
- Customer management
- Branch management
- Account management
- Transaction management
- Loan management
- Audit log tracking
- Reports and banking data overview
- Employee-based login and access

## Technology Stack

- **Frontend:** React.js, Vite
- **Backend:** Node.js, Express.js
- **Database:** MySQL-compatible TiDB
- **Authentication:** JWT
- **Deployment:** Render

## Database Modules

- Branch
- Customer
- Account
- Transaction
- Loan
- User
- Audit Log

## Project Structure

```text
Nexora-Bank-Management/
├── frontend/
│   ├── src/
│   └── package.json
│
└── backend/
    ├── src/
    ├── database/
    ├── package.json
    └── .env
```

## Purpose

This project demonstrates the practical implementation of database management concepts, including relational database design, data organization, CRUD operations, SQL queries, transaction handling and database connectivity in a full-stack application.


## Installation of Razorpay

An online deposit way via razorpay has also been provided via whiich online deposit can be done easily.

## ACID Properties of Transactions

These are the some properties which were added as the part of making our databse secure one
ACID properties ensure reliable and consistent execution of database transactions.
• Atomicity: A transaction is completed entirely or not at all. If one step fails, the 
entire transaction is rolled back.

• Consistency: A transaction keeps the database in a valid state by maintaining 
constraints and rules.

• Isolation: Multiple transactions execute without interfering with each other's 
intermediate results.

• Durability: Once a transaction is committed, the changes remain saved even if 
the system crashes.

Example in Nexora Bank: During a money transfer, money is deducted from one 
account and credited to another. ACID properties help ensure the transfer is handled 
reliably so partial changes don't leave the database inconsistent.

## Project Status

Developed as an academic DBMS capstone project.
