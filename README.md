## 📂 Project Structure

- **Interior_Designing_SRS.pdf** → Software Requirement Specification (SRS)  
  - Defines project scope, purpose, intended audience, modules, and entity interactions.  
  - Includes fact-finding, interviews, and background research.  

- **ER_with_normalization.pdf** → ER Diagram & Normalization  
  - Contains the **ER model**, mapping to relational schema.  
  - Step-by-step normalization up to **BCNF** with anomalies and refinements.  

- **SQL_Queries_Interior_designing.pdf** → SQL Implementation  
  - DDL Scripts for table creation (`Client`, `Designer`, `Supplier`, `Project`, `Order`, etc.).  
  - Insert statements with sample data for testing.  
  - Constraints, primary keys, foreign keys, and relationships are defined.

## ⚙️ Key Features

1. **Entity Coverage**
   - Clients: Manage budget, contact, and project requirements.  
   - Designers: Showcase portfolios, manage projects, and appointments.  
   - Suppliers: List products with cost, certification, and experience.  
   - Projects: Track timelines, costs, and statuses.  
   - Financials: Manage transactions, payments, and discounts.  

2. **Functionalities**
   - Appointment scheduling between clients, designers, and suppliers.  
   - Multi-level review system (clients, designers, suppliers).  
   - Order management linking products, designers, and suppliers.  
   - Financial tracking with discount management.  

3. **Database Design**
   - ER diagram with relationships.  
   - Normalization applied from **1NF → 2NF → 3NF → BCNF**.  
   - Avoids anomalies (update, insert, delete).  

---

## 📊 Results

- **SRS Outcomes**  
  - Identified key problems in the interior designing industry (lack of transparency, supplier discovery, budget tracking).  
  - Defined modules for each stakeholder (Portfolio Management, Quotation/Billing, Product Listing, Analytics).  

- **ER & Normalization**  
  - Designed ER diagram mapping stakeholders and their relationships.  
  - Achieved **BCNF**, eliminating redundancies and anomalies.  

- **SQL Implementation**  
  - Successfully implemented normalized schema in SQL.  
  - Populated with test data (`Clients`, `Products`, `Orders`).  
  - Ensured relational integrity with primary/foreign keys.  

---

## 🚀 How to Run

1. Install any SQL-compatible DBMS (PostgreSQL / MySQL / Oracle).  
2. Run the provided DDL scripts from **SQL_Queries_Interior_designing.pdf**.  
3. Insert the sample data into respective tables.  
4. Test queries for appointments, reviews, orders, and financial tracking.  

---

## 📌 Key Learnings

- **Requirement Gathering (SRS)** ensures that real-world needs of designers, clients, and suppliers are captured.  
- **ER Modeling with Normalization** improves database consistency, avoids redundancy, and minimizes anomalies.  
- **SQL Implementation** demonstrates the transition from theory to practical schema with integrity constraints.  
- **Stakeholder Interaction** (Designers ↔ Clients ↔ Suppliers) can be efficiently managed with a well-structured DBMS.  

---
