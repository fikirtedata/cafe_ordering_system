# Café Ordering and Management System

## 1. Introduction

### 1.1 Purpose
The purpose of this project is to develop a digital café ordering and management system that allows customers to place orders using their phones while enabling café staff to manage orders and daily operations.

### 1.2 Project Objectives
- Allow customers to browse a digital menu.
- Enable customers to place orders using table QR codes.
- Allow chefs to receive and manage orders.
- Notify waitresses when orders are ready.
- Allow managers to monitor café operations.
- Manage customer complaints.
- Manage menu items and staff accounts.

### 1.3 Project Scope
The first version will be a mobile-first online application.

Payment integration is still under investigation and will be decided later.

Table occupancy management is excluded from the current version.
## 2. Overall Description

### 2.1 Product Perspective

The Café Ordering and Management System is an online application designed to support the ordering and operational activities of a café.

Customers interact with the system through their mobile phones by scanning QR codes placed on café tables.

The system connects customers, chefs, waitresses, and the manager through a shared platform.
### 2.2 User Classes and Characteristics

The system has four main user classes:

#### 1. Customer
- Scans the QR code assigned to a café table.
- Views the digital menu.
- Selects food and drinks.
- Specifies special instructions or preferences.
- Reviews and confirms orders.
- Makes payment (payment integration to be determined).
- Tracks order status.
- Submits complaints.
- Views complaint responses and status.

#### 2. Chef
- Logs into the kitchen interface using an individual account.
- Views the shared order queue.
- Takes the oldest unclaimed order.
- Marks an order as being prepared.
- Prepares multiple orders when possible.
- Marks completed orders as ready.

#### 3. Waitress
- Logs into the system using an individual account.
- Receives notifications when orders are ready.
- Views order details and table numbers.
- Delivers food to the correct table.
- Marks orders as delivered.

#### 4. Manager
- Logs into the management dashboard.
- Monitors all orders and their statuses.
- Monitors chefs and waitresses.
- Receives notifications about late orders.
- Reviews and responds to customer complaints.
- Adds, edits, and deactivates staff accounts.
- Adds, edits, and removes menu items.
- Updates item prices, ingredients, and preparation times.
- Manages menu availability.
## 3. Functional Requirements

### 3.1 Customer Requirements

- FR-01: The system shall allow customers to access the digital menu by scanning a table-specific QR code.
- FR-02: The system shall display available food and drink items.
- FR-03: The system shall allow customers to select menu items.
- FR-04: The system shall allow customers to specify special instructions.
- FR-05: The system shall display an order summary before confirmation.
- FR-06: The system shall allow customers to confirm orders.
- FR-07: The system shall allow customers to track their active order status.
- FR-08: The system shall allow customers to submit complaints.
- FR-09: The system shall allow customers to view complaint status and manager responses.

### 3.2 Chef Requirements

- FR-10: The system shall display a shared queue of unclaimed orders.
- FR-11: The system shall display the oldest unclaimed order first.
- FR-12: The system shall allow chefs to claim orders.
- FR-13: The system shall assign claimed orders to the responsible chef.
- FR-14: The system shall start the preparation timer when a chef marks an order as being prepared.
- FR-15: The system shall allow chefs to mark orders as ready.
- FR-16: The system shall support multiple chefs preparing different orders simultaneously.

### 3.3 Waitress Requirements

- FR-17: The system shall notify waitresses when orders are ready.
- FR-18: The system shall display ready orders and their table numbers.
- FR-19: The system shall allow waitresses to mark orders as delivered.

### 3.4 Manager Requirements

- FR-20: The system shall provide a dashboard displaying all orders and their statuses.
- FR-21: The system shall notify the manager when preparation exceeds the expected time.
- FR-22: The system shall allow the manager to monitor staff activities.
- FR-23: The system shall allow the manager to manage staff accounts.
- FR-24: The system shall allow the manager to add, edit, and remove menu items.
- FR-25: The system shall allow the manager to update menu prices and preparation times.
- FR-26: The system shall allow the manager to manage menu item availability.
- FR-27: The system shall allow the manager to review and respond to complaints.
## 4. Non-Functional Requirements

### 4.1 Performance
- NFR-01: The system shall load the digital menu within 3 seconds under normal network conditions.

### 4.2 Security
- NFR-02: The system shall prevent unauthorized users from accessing customer and staff information.

### 4.3 Reliability
- NFR-03: The system shall ensure that successfully confirmed orders are stored without being lost due to transaction failures.
- NFR-04: The system shall handle failed transactions without saving incomplete orders.
### 4.4 Usability
- NFR-05: The system shall allow customers to browse the menu and place orders without creating an account or providing personal information.
- NFR-06: The system shall provide a simple, mobile-friendly interface that customers can navigate easily.