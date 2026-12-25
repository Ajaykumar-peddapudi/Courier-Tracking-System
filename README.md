# 📦 Courier Tracking System (MySQL 8.x)
A complete relational database application built with **MySQL 8.x** to manage parcel bookings, courier assignments, branch operations, real-time shipment tracking, and payments.

## 📑 Table of Contents

* [Project Overview](#-project-overview)
* [Repository Structure](#-repository-structure)
* [Database Schema & ER Model](#-database-schema--er-model)
* [Key Business Rules](#-key-business-rules)
* [Getting Started](#-getting-started)
* [Database Features](#-database-features)
* [Reporting Queries](#-reporting-queries)

## 🚀 Project Overview

The **Courier Tracking System** provides a structured database solution for logistics and delivery operations. Customers can register and book shipments between an origin branch and a destination branch. Couriers are assigned based on availability, tracking logs record every movement of a parcel, and payment details are automatically managed and monitored.

### Key Objectives

* Maintain **customer**, **courier**, and **branch** information.
* Create **shipments** and assign available couriers.
* Track shipment **status, date, time, and location history**.
* Record shipment charges and monitor **payment statuses**.
* Automate business rules using **triggers** and simplify reporting with **views** and **stored procedures**.

## 📂 Repository Structure

```text
courier-tracking-system/
├── docs/
│   └── Courier_Tracking_System_project.pdf   # Full project documentation & ER diagram
├── sql/
│   ├── 01_schema.sql                         # Database & table creation scripts
│   ├── 02_sample_data.sql                    # Sample INSERT statements
│   ├── 03_views_procedures_triggers.sql      # Views, stored procedures & triggers
│   └── 04_queries_and_reports.sql            # Operational & reporting SQL queries
└── README.md                                 # Project README
```

## 🗂 Database Schema & ER Model

The database (`CourierTrackingDB`) consists of **6 normalized tables**:

| Table | Description | Primary Key | Foreign Keys |
| :--- | :--- | :--- | :--- |
| **`Customer`** | Stores registered customer details | `customer_id` | — |
| **`Courier`** | Stores delivery personnel and availability | `courier_id` | — |
| **`Branch`** | Stores courier branch locations | `branch_id` | — |
| **`Shipment`** | Stores parcel booking details, weight, charges, and status | `shipment_id` | `customer_id`, `courier_id`, `origin_branch_id`, `destination_branch_id` |
| **`Tracking`** | Logs chronological movement updates for shipments | `tracking_id` | `shipment_id`, `branch_id` |
| **`Payment`** | Stores payment details (1:1 with `Shipment`) | `payment_id` | `shipment_id` (`UNIQUE`) |

### Relationships & Cardinality

* **Customer `1 : M` Shipment** — One customer can book many shipments.
* **Courier `1 : M` Shipment** — One courier can be assigned to many shipments.
* **Branch `1 : M` Shipment** — A branch can act as both the origin and destination for many shipments.
* **Shipment `1 : M` Tracking** — Each shipment can have multiple tracking updates.
* **Branch `1 : M` Tracking** — Each tracking update is recorded at a specific branch.
* **Shipment `1 : 1` Payment** — Each shipment has exactly one payment record.

## 📜 Key Business Rules

* Customers must be registered before booking a shipment.
* Couriers marked as **`UNAVAILABLE`** cannot be assigned to new shipments (enforced via trigger).
* **Allowed Shipment Statuses:** `BOOKED`, `PICKED_UP`, `IN_TRANSIT`, `OUT_FOR_DELIVERY`, `DELIVERED`, `CANCELLED`.
* **Allowed Payment Statuses:** `PENDING`, `PAID`, `FAILED`, `REFUNDED`.
* **Allowed Payment Methods:** `CASH`, `UPI`, `CARD`, `NET_BANKING`.

## ⚡ Getting Started

### Prerequisites

* **MySQL 8.x** installed on your machine.
* A SQL client (**MySQL Workbench**, **DBeaver**, or **MySQL CLI**).

### Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/courier-tracking-system.git
   cd courier-tracking-system
   ```

2. **Create the Database:**
   ```sql
   CREATE DATABASE CourierTrackingDB;
   USE CourierTrackingDB;
   ```

3. **Run the SQL Scripts in Order:**
   * **Step 1:** Create tables (`Customer`, `Courier`, `Branch`, `Shipment`, `Tracking`, `Payment`).
   * **Step 2:** Insert sample data (initial test records with IDs `1–5`).
   * **Step 3:** Create Views, Stored Procedures, and Triggers.

## 🛠 Database Features

### 1. Views
* **`Shipment_Details_View`** — Consolidated view of shipments with customer, courier, and origin/destination branch names.
* **`Tracking_History_View`** — Tracking logs joined with branch details.
* **`Payment_Details_View`** — Payment records linked with shipment and customer details.

### 2. Stored Procedures
* **`GetCustomerShipments(IN p_customer_id INT)`** — Retrieves all shipments for a given customer.
* **`GetTotalShipments(OUT p_total INT)`** — Returns the total count of shipments.
* **`UpdateShipmentStatus(IN p_shipment_id INT, INOUT p_status VARCHAR(30))`** — Updates and returns the latest status of a shipment.

### 3. Triggers
* **`CheckCourierAvailability` (`BEFORE INSERT` on `Shipment`):** Prevents assigning a courier whose availability is not `'AVAILABLE'`.
* **`CreateShipmentPayment` (`AFTER INSERT` on `Shipment`):** Automatically creates a `'PENDING'` payment record matching the shipment's delivery charge.
* **`UpdateShipmentFromTracking` (`AFTER INSERT` on `Tracking`):** Automatically updates the main `Shipment` table's status whenever a new tracking log is inserted.

## 📊 Reporting Queries

Included SQL reports cover:
* Total number of shipments grouped by status.
* Total revenue generated from `'PAID'` payments.
* Courier-wise shipment count (`LEFT JOIN`).
* Latest tracking update for every shipment.
* List of active shipments (not yet `'DELIVERED'` or `'CANCELLED'`).
