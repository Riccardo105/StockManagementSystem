# Full-Stack Inventory Management System

An enterprise-style desktop application built with **Java** and **JavaFX**, leveraging **Hibernate ORM** and a cloud-hosted **MySQL** database (Aiven). The system applies robust **Object-Oriented Programming (OOP)** methodologies, modular design patterns, and Role-Based Access Control (RBAC) to manage product inventories, user roles, and transactional data securely and efficiently.

---

## 🚀 Key Features

- **Object-Oriented Architecture:** Multi-layered MVC + Service architecture enforcing strong encapsulation, interface segregation, and single responsibility.
- **Role-Based Access Control (RBAC):** Granular permission management restricting system capabilities (e.g., admin vs. standard staff).
- **Data Persistence & ORM:** Integrated **Hibernate ORM** with Data Access Object (DAO) and Data Transfer Object (DTO) patterns for type-safe CRUD operations.
- **Cloud Database Integration:** Production-ready **MySQL** relational database schema hosted on **Aiven Cloud Platform**.
- **Interactive GUI:** Dynamic, responsive desktop interface designed using **JavaFX**.

---

## 🏗 System Architecture

The application is structured into distinct logical layers to ensure decoupling and maintainability:

┌─────────────────────────────────────────┐
│          JavaFX Presentation (UI)       │
└────────────────────┬────────────────────┘
                     │  (DTOs / Controllers)
┌────────────────────▼────────────────────┐
│              Service Layer              │  <-- Business Logic & Validation
└────────────────────┬────────────────────┘
                     │  (DAOs / Entities)
┌────────────────────▼────────────────────┐
│         Persistence / ORM (Hibernate)   │
└────────────────────┬────────────────────┘
                     │  (JDBC / Cloud SSL)
┌────────────────────▼────────────────────┐
│           MySQL Database (Aiven)        │
└─────────────────────────────────────────┘
🛠 Tech Stack & Tools
Programming Language: Java 17+

UI Framework: JavaFX

ORM / Persistence: Hibernate, JPA

Database: MySQL (Hosted on Aiven)

Design Patterns: MVC, DAO, DTO, Service Layer, Singleton, Factory

Build Tool: Maven / Gradle
