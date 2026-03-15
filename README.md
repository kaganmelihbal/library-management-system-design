# Library Management System — Architecture Study

This repository is a **software architecture portfolio project** for a Library Management System.  
The focus is on demonstrating an understanding of clean architecture principles, not on building a production application.

---

## Project Purpose

The goal of this project is to apply **Domain-Driven Design (DDD)** and **Hexagonal Architecture (Ports & Adapters)** to a familiar, real-world domain — a library. It covers how to model the core domain and separate business logic from infrastructure concerns.

---

## Concepts & Technologies

| Area | Details |
|------|---------|
| Architecture Style | Hexagonal Architecture (Ports & Adapters) |
| Design Approach | Domain-Driven Design (DDD) |
| Diagram Tool | PlantUML |

---

## What's Included

### Architecture Documentation (`ARCHITECTURE.md`)
- **Domain Overview** — Brief description of the library domain
- **Bounded Contexts** - Catalog and Lending contexts with their responsibilities and boundaries
- **Domain Model** — Core entities: `Book`, `Member`, `Borrow`, `Hold`
- **Domain Model Diagram** — PlantUML class diagram showing relationships
- **Sequence Diagrams (PlantUML)** — Source code for all interaction flows
  - `Borrow Book` — Happy path + book not available error
  - `Return Book` — Happy path + not found / already returned errors
  - `Hold Book` — Happy path + book not borrowed / not found errors

### Domain Model (`/domain-model/`)
The domain model is provided as an image in the `/domain-model` folder.
It shows the main entities (Member, Book, Borrow, Hold) and their relationships.

### Sequence Diagrams (`/diagrams/`)
Sequence diagrams are provided as image files in the `/sequence-diagrams` folder. They illustrate the main flows such as:
- Borrowing a book
- Placing a hold on a book
- Returning a book

> These diagrams were created separately and are included as images.

---

## Repository Structure

```
library-management-system-design
├─ README.md
├─ ARCHITECTURE.md
├─ domain-model
│   └─ domain-diagram.png
│
├─ sequence-diagrams
    ├─ borrow-book.png
    ├─ return-book.png
    └─ hold-book.png

    
```

## Notes

- This is a **conceptual design project** — no running application code is included.
- The project is intentionally kept simple to focus on architecture clarity.
- Diagrams were designed to be easy to read and understand at a student level.

---

## Author

**https://github.com/kaganmelihbal**
