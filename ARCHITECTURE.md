# Library Management System — Architecture Documentation

> An architecture design project demonstrating Domain-Driven Design (DDD) for a Library Management System.

---

## 1. Domain Overview

A Library Management System allows a library to manage its book inventory and member activity. Members can borrow available books and place holds on books that are currently checked out. The system tracks the lifecycle of each borrow — from checkout to return — and manages reservations in a simple queue. The goal of this project is to model these real-world library concepts using clean architectural patterns.

---

## 2. Bounded Contexts

The Library Management System is divided into two bounded contexts, each responsible for a distinct part of the domain.

### Catalog Context
Manages the book inventory and availability status. This context owns the `Book` entity and `BookStatus` enum. It is responsible for knowing what books exist in the library and whether they are available.

### Lending Context
Manages all borrowing and reservation activity. This context owns the `Member`, `Borrow`, and `Hold` entities, as well as the `Email` value object. It is responsible for tracking who borrowed which book, when it was returned, and who is waiting in the hold queue.

---

| Context | Owns |
|---------|------|
| Catalog | `Book`, `BookStatus` |
| Lending | `Member`, `Borrow`, `Hold`, `Email` |

> These two contexts communicate through the `Book` entity — the Lending context references `Book` when a borrow or hold is created, but does not own or modify the catalog data directly.

---

## 3. Domain Model

The core domain is built around four Aggregate Roots and a Value Object:

### Book `«Aggregate Root»`
| Attribute | Type | Description |
|-----------|------|-------------|
| `bookId` | `String` | Unique identifier |
| `title` | `String` | Title of the book |
| `author` | `String` | Author name |
| `status` | `BookStatus` | AVAILABLE / BORROWED / ON_HOLD |

### Member `«Aggregate Root»`
| Attribute | Type | Description |
|-----------|------|-------------|
| `memberId` | `String` | Unique identifier |
| `name` | `String` | Full name |
| `email` | `Email` | Contact email — see Value Object below |

### Borrow `«Aggregate Root»`
| Attribute | Type | Description |
|-----------|------|-------------|
| `borrowId` | `String` | Unique identifier |
| `borrowDate` | `LocalDate` | Date borrowed |
| `returnDate` | `LocalDate` | Date returned (nullable) |

### Hold `«Aggregate Root»`
| Attribute | Type | Description |
|-----------|------|-------------|
| `holdId` | `String` | Unique identifier |
| `holdDate` | `LocalDate` | Date hold was placed — determines queue order |

> Queue order is derived from `holdDate` at the application layer — no extra attribute needed. The earliest `holdDate` for a given book is first in line.

### Email `«Value Object»`
| Attribute | Description |
|-----------|-------------|
| `value` | The email address string |
| `validate()` | Ensures correct email format |

> `Email` is immutable and has no identity of its own — it only exists as part of a `Member`. Two `Email` objects with the same value are considered equal.

---

## 4. Domain Model Diagram

```plantuml
@startuml Domain_Model

class Book <<Aggregate Root>> {
  + bookId : String
  + title : String
  + author : String
  + status : BookStatus
}

enum BookStatus {
  AVAILABLE
  BORROWED
  ON_HOLD
}

class Member <<Aggregate Root>> {
  + memberId : String
  + name : String
  + email : Email
}

class Email <<Value Object>> {
  + value : String
  + validate()
}

class Borrow <<Aggregate Root>> {
  + borrowId : String
  + borrowDate : LocalDate
  + returnDate : LocalDate
}

class Hold <<Aggregate Root>> {
  + holdId : String
  + holdDate : LocalDate
}

Member  "1"    --> "0..*" Borrow : places
Borrow  "0..*" --> "1"   Book   : references

Member  "1"    --> "0..*" Hold   : places
Hold    "0..*" --> "1"   Book   : reserves

Member *--> Email   : has
Book   -->  BookStatus : uses

@enduml
```

## 5. Sequence Diagram

### Borrow Book
> Happy path + book not available error
```plantuml
@startuml Borrow_Book_Sequence

actor Client

participant "BorrowController" as Controller
participant "BorrowService"    as Service
participant "UnitOfWork"       as UoW
participant "BookRepository"   as BookRepo

Client -> Controller : POST /borrows\n(memberId, bookId)
activate Controller

Controller -> Service : borrowBook(memberId, bookId)
activate Service

Service -> UoW : begin()
activate UoW

UoW -> BookRepo : findById(bookId)
activate BookRepo
BookRepo --> UoW : Book
deactivate BookRepo

alt book.status == AVAILABLE

    Service -> Service : book.status = BORROWED
    Service -> Service : new Borrow(memberId, book)

    UoW -> BookRepo : save(borrow)
    activate BookRepo
    BookRepo --> UoW : ok
    deactivate BookRepo

    Service -> UoW : commit()
    deactivate UoW

    Service --> Controller : BorrowResponse
    deactivate Service

    Controller --> Client : 201 Created
    deactivate Controller

else book.status != AVAILABLE

    Service -> UoW : rollback()
    deactivate UoW

    Service -> Service : throw BookNotAvailableException
    deactivate Service

    Controller --> Client : 409 Conflict
    deactivate Controller

end

note over UoW
  UoW wraps findById + save in a single
  transaction — either both succeed or
  both roll back.
end note

@enduml
```

---

### Return Book
> Happy path + not found / already returned errors
```plantuml
@startuml Return_Book_Sequence

actor Client

participant "BorrowController" as Controller
participant "BorrowService"    as Service
participant "UnitOfWork"       as UoW
participant "BorrowRepository" as BorrowRepo

Client -> Controller : PATCH /borrows/{borrowId}/return
activate Controller

Controller -> Service : returnBook(borrowId)
activate Service

Service -> UoW : begin()
activate UoW

UoW -> BorrowRepo : findById(borrowId)
activate BorrowRepo
BorrowRepo --> UoW : Borrow
deactivate BorrowRepo

alt borrow exists && returnDate == null

    Service -> Service : borrow.returnDate = today
    Service -> Service : check holds by holdDate ASC
    Service -> Service : book.status = ON_HOLD / AVAILABLE

    UoW -> BorrowRepo : save(borrow)
    activate BorrowRepo
    BorrowRepo --> UoW : ok
    deactivate BorrowRepo

    Service -> UoW : commit()
    deactivate UoW

    Service --> Controller : ReturnResponse
    deactivate Service

    Controller --> Client : 200 OK
    deactivate Controller

else borrow not found || returnDate != null

    Service -> UoW : rollback()
    deactivate UoW

    Service -> Service : throw BorrowNotFoundException /\nAlreadyReturnedException
    deactivate Service

    Controller --> Client : 404 / 409
    deactivate Controller

end

note over UoW
  Queue check: if hold exists →
  book.status = ON_HOLD, next member notified.
  Else → AVAILABLE.
end note

@enduml
```

---

### Hold Book
> Happy path + book not borrowed / not found errors
```plantuml
@startuml Hold_Book_Sequence

actor Client

participant "HoldController" as Controller
participant "HoldService"    as Service
participant "UnitOfWork"     as UoW
participant "BookRepository" as BookRepo
participant "HoldRepository" as HoldRepo

Client -> Controller : POST /holds\n(memberId, bookId)
activate Controller

Controller -> Service : placeHold(memberId, bookId)
activate Service

Service -> UoW : begin()
activate UoW

UoW -> BookRepo : findById(bookId)
activate BookRepo
BookRepo --> UoW : Book
deactivate BookRepo

alt book.status == BORROWED

    Service -> Service : new Hold(memberId, book, today)
    Service -> Service : book.status = ON_HOLD

    UoW -> HoldRepo : save(hold)
    activate HoldRepo
    HoldRepo --> UoW : ok
    deactivate HoldRepo

    Service -> UoW : commit()
    deactivate UoW

    Service --> Controller : HoldResponse
    deactivate Service

    Controller --> Client : 201 Created
    deactivate Controller

else book.status == AVAILABLE || book not found

    Service -> UoW : rollback()
    deactivate UoW

    Service -> Service : throw BookNotBorrowedException /\nBookNotFoundException
    deactivate Service

    Controller --> Client : 409 / 404
    deactivate Controller

end

note over UoW
  A hold can only be placed if the book
  is currently BORROWED. Queue order is
  determined by holdDate.
end note

@enduml
```

## 6. README

See [README.md](./README.md) for the full GitHub project description.
