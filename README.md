# 🎸 Music Store Database Management System

## 📖 Project Overview
This project consists of the complete design and implementation of a relational database system for a musical instrument store. It covers the entire lifecycle, from conceptual modeling to advanced database programming using **Oracle SQL and PL/SQL**.

The system efficiently manages core business operations:
* **Inventory & Products:** Managing categories, musical instruments (guitars, pianos, drums, etc.), accessories, and stock levels.
* **Suppliers:** Tracking partnerships with major brands (e.g., Yamaha, Fender, Shure).
* **HR & Sales:** Managing employees (managers, sellers), clients, complex orders, payment methods, and deliveries.

## 🛠️ Technical Implementation & Highlights
This project demonstrates advanced backend database management skills, highlighting complex **PL/SQL** logic:

* **Database Schema Design:**
  * Normalized relational schema with 14 interrelated tables.
  * Robust data integrity using Primary/Foreign Keys, UNIQUE constraints, and complex CHECK constraints.
  * Implementation of Sequences for automated ID generation.

* **Advanced PL/SQL Programming:**
  * **Collections:** Advanced usage of `VARRAY`, `Nested Tables`, and `Associative Arrays (Index-by tables)` for complex data processing (e.g., generating financial reports for clients).
  * **Cursors:** Implementation of implicit and parameterized explicit cursors for hierarchical data extraction (e.g., stock reports grouped by category).
  * **Exception Handling:** Robust error management using `NO_DATA_FOUND`, `TOO_MANY_ROWS`, and custom User-Defined Exceptions (`RAISE_APPLICATION_ERROR`).
  * **Modularity:** Encapsulation of inventory logic within a **PL/SQL Package** (`pkg_gestiune_produse`) containing functions, procedures, and custom `RECORD` types.
  * **Database Triggers:** Implementation of both DML and DDL triggers for business logic enforcement (e.g., preventing price hikes >20%) and database security (e.g., blocking `DROP TABLE` commands).

## ⚙️ Tools & Technologies
* **Language:** Oracle SQL, PL/SQL
* **Concepts:** DDL, DML, TCL, Triggers, Packages, Stored Procedures, Functions, Cursors.

## 📁 File Structure
* `234_Roibu_Amelia_Maria_proiect.docx`: Comprehensive technical documentation (Romanian).
* `234_Roibu_Amelia_Maria_sursa.txt`: Full SQL and PL/SQL source code (schema creation, data population, routines).
* Diagram files: Conceptual and Entity-Relationship (ER) models.
