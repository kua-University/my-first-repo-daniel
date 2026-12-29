# Topic 3: Agile Methodology — Library Management System

## 1. Overview
This document outlines the Agile planning artifacts (Product Backlog, User Stories, and Sprint 1 Plan) for the **Library Management System** using the Scrum framework.

## 2. User Stories (Product Backlog)

| ID | Role | User Story | Priority | Story Points |
| :--- | :--- | :--- | :--- | :--- |
| **US-01** | Member | As a Member, I want to search the book catalog by title or author, so that I can quickly find available books. | High | 3 |
| **US-02** | Member | As a Member, I want to borrow an available book, so that I can read it at home. | High | 5 |
| **US-03** | Member | As a Member, I want to return a borrowed book, so that my account stays in good standing. | High | 3 |
| **US-04** | Librarian | As a Librarian, I want to add new books to the catalog, so that members have access to updated resources. | Medium | 3 |
| **US-05** | Librarian | As a Librarian, I want to issue books to members and track due dates, so that library inventory stays accurate. | Medium | 5 |

## 3. Sprint 1 Plan (Duration: 2 Weeks)
* **Sprint Goal:** Deliver core catalog search and book borrowing functionality for members.
* **Selected Stories:** `US-01` (Search Catalog), `US-02` (Borrow Book), `US-04` (Add Book)
* **Total Effort:** 11 Story Points

### Sprint 1 Task Board (Kanban)
* **To Do:** Implement `issueBook()` and due-date tracking (`US-05`)
* **In Progress:** Build book borrowing workflow (`US-02`)
* **Done:** Design Use Case & Class diagrams, set up catalog search (`US-01`), add new book form (`US-04`)