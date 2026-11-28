# 🚀 YourWay — Backend Engineering Project

> A platform that brings educational opportunities, scholarships, volunteering opportunities, and job openings into one place.

`Note: The source code is not publicly available, in compliance with company confidentiality and intellectual property rights.`

🌐 **Live Website:** [Visit YourWay](https://yourway.masar-initive.online/)

---

## 📌 Overview

**YourWay** is a platform designed to bring educational opportunities, scholarships, volunteering opportunities, and job openings into one place.

The platform enables users to discover opportunities, search and filter listings, view detailed information, and save opportunities for later. Registered users can also contribute by submitting new opportunity requests and proposing updates to opportunities they originally submitted. Administrative users review these submissions before they become part of the platform.

The platform provides external application links; the actual application process takes place on the destination website.

This repository documents the backend engineering work, architecture, technical decisions, and challenges behind the project. The proprietary source code is not included due to company confidentiality and intellectual-property restrictions.

## 👨‍💻 My Role

I was responsible for the backend development lifecycle, from requirements analysis to implementation and testing.

My responsibilities included:

- 📝 Gathering and analyzing business requirements.
- 🧩 Translating requirements into backend functionality and business rules.
- 🗄️ Designing the database structure and domain model.
- 🏗️ Defining the backend architecture and project structure.
- 🔌 Designing and implementing RESTful APIs.
- 🔐 Implementing authentication, authorization, and application workflows.
- ⚙️ Implementing domain and application logic.
- 🔄 Handling data consistency and file-storage operations.
- 🧪 Testing the implemented functionality.
- 🚢 Supporting deployment through Docker and Dokploy.

I worked closely with the frontend team to align API contracts and ensure that backend responses provided the data required by the user interface.

## 🛠️ Technology Stack

| Area | Technology |
|---|---|
| Backend Framework | ASP.NET Core |
| Programming Language | C# |
| Database | Microsoft SQL Server |
| ORM | Entity Framework Core |
| Authentication | JWT and Cookies |
| File Storage | Local Disk Storage |
| Containerization | Docker |
| Deployment Interface | Dokploy |

## 🏛️ Architecture & Engineering Decisions

### 🧱 Clean Architecture

I structured the backend using **Clean Architecture** to separate responsibilities and reduce coupling between application components.

The architecture separates domain rules from application workflows, infrastructure concerns, and API delivery. This makes the system easier to maintain and allows individual parts to evolve without unnecessarily affecting the rest of the application.

### 🔀 CQRS

I used **Command Query Responsibility Segregation (CQRS)** to separate operations that modify application state from operations that retrieve data.

- **Commands:** Handle operations that create, update, or otherwise change data.
- **Queries:** Handle data retrieval without modifying application state.

This separation provides clearer responsibilities and makes application workflows easier to maintain and extend.

### 💎 Domain-Centric Business Logic

One of the important architectural decisions was placing business rules in the Domain layer rather than concentrating them in API controllers or infrastructure services.

To support this approach, I worked with domain concepts and abstractions including:

- Rich Entities
- Domain Services
- Checkers
- Repository abstractions

This approach helped centralize business rules and make domain behavior more explicit.

### 💉 Dependency Injection

I used ASP.NET Core's built-in Dependency Injection container to manage service registration and lifetimes.

The application uses different service lifetimes according to component requirements. For example, `DbContext` is registered with a **Scoped** lifetime.

### 🔄 Transactions & Data Consistency

I used database transactions to maintain consistency across operations that involve multiple database changes.

File storage introduced an additional consistency challenge because images are stored on the local disk rather than inside the database.

For operations involving image uploads, I implemented a compensating-action approach:

1. Store the uploaded image on disk.
2. Persist the associated data in SQL Server.
3. If database persistence fails, delete the previously stored image.

This prevents failed database operations from leaving unnecessary image files behind.

## ✨ Core Platform Capabilities

The backend supports the platform's main workflows, including:

- 🔐 User registration, login, and account management.
- 👥 Role-based administrative capabilities.
- 📚 Opportunity creation and management.
- 🔎 Opportunity search and filtering.
- 🔖 Saved opportunities.
- 📌 Pinned opportunities.
- 📩 User-submitted opportunity creation requests.
- 📝 User-submitted opportunity update requests.
- ✅ Administrative review and approval/rejection workflows.
- 📢 Advertisement management.
- 🗑️ Soft deletion of opportunities.

The system enforces business constraints such as limits on pending requests and pinned opportunities, as well as ownership and authorization rules.

## 🧠 Engineering Challenges & Lessons Learned

### 1. 🤝 Understanding Business Requirements and API Contracts

One of my initial challenges was understanding exactly what users expected from the platform.

I initially struggled to translate those expectations into a clear representation of the data that the frontend needed from the backend. It was not always obvious what information each API response should contain or how the data should be structured.

I addressed this by collaborating closely with the frontend team and drawing diagrams to visualize the required data structures and interactions.

This process helped clarify the API contracts and establish a better understanding between frontend and backend development.

**What I learned:** Backend API design is not only about exposing database data. It requires understanding user workflows and designing response contracts around the actual needs of the application.

### 2. 🧩 Designing a Domain Model Around Business Rules

Another major challenge was adopting a domain-centric approach to business logic for the first time.

Instead of keeping most business logic in application services, I aimed to represent the business rules within the Domain layer. This required me to work with Rich Entities, Domain Services, Checkers, and Repository abstractions.

The transition was challenging because it required a different way of thinking about application design and responsibility boundaries.

Through implementation and experimentation, I developed a better understanding of how to model business behavior and keep domain rules separate from infrastructure concerns.

**What I learned:** A good domain model is not simply a representation of database tables. It should express the business concepts, rules, and constraints that define how the system behaves.

## 📈 Project Status

The implemented project scope is complete, and development is ongoing as the platform continues to evolve.

## 🔒 Confidentiality Notice

The source code and proprietary implementation details are not publicly available due to company confidentiality and intellectual-property restrictions.

This documentation is intended to demonstrate the engineering work, architectural decisions, technical experience, and problem-solving involved in building the YourWay backend without disclosing confidential company assets.

---

🌐 **Explore the platform:** [https://yourway.masar-initive.online/](https://yourway.masar-initive.online/)
