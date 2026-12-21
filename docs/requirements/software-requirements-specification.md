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