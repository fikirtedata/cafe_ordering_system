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
 ## 5. Use Case Descriptions

### 5.1 Use Case: Place an Order

**Use Case ID:** UC-01

**Primary Actor:** Customer

**Supporting Actors:** Chef, Manager, Payment Service (external system; integration to be determined)

**Goal:** Allow customers to select food and drinks, confirm their order, and complete payment.

**Preconditions:**
- The customer is at a café table with a valid QR code.
- The system is accessible.
- The selected menu items are available.

**Main Flow:**

1. Customer scans the QR code assigned to the table.
2. System identifies the table.
3. System displays the digital menu.
4. Customer selects food and drinks.
5. Customer specifies the quantity of each item.
6. Customer adds special instructions or customizations, if needed.
7. System checks the availability of selected items.
8. System displays the order summary and total amount.
9. Customer reviews and confirms the order.
10. System initiates the payment process.
11. Customer completes payment.
12. System records the successful payment.
13. System saves the order with the status Pending.
14. System adds the order to the shared chef queue.
15. System makes the order visible on the manager's dashboard.
16. System displays an order confirmation to the customer.

**Alternative Flow A: Unavailable Items**

1. System detects that one or more selected items are unavailable.
2. System informs the customer which items are unavailable.
3. System removes the unavailable items from the order summary.
4. System recalculates the total amount.
5. Customer reviews the updated order.
6. Customer confirms the revised order.

**Alternative Flow B: Payment Failure**

1. Payment attempt fails.
2. System informs the customer that payment was unsuccessful.
3. System keeps the order in Pending Payment status.
4. Customer can retry payment.
5. After successful payment, the system records the payment and changes the order status to Pending.
6. The order enters the chef's queue.

**Postconditions:**
- A successfully paid order is saved in the system.
- The order has a unique order number.
- The order status is Pending.
- The chef can see the order in the shared queue.
- The manager can see the order on the management dashboard.

**Business Rules:**
- Only successfully paid orders enter the chef's queue.
- Orders are displayed in the chef queue using FIFO (First In, First Out).
- Customers cannot modify or cancel confirmed orders.
- Only authorized staff can access staff interfaces.
### 5.2 Use Case: Claim and Prepare an Order

**Use Case ID:** UC-02

**Primary Actor:** Chef

**Supporting Actors:** Manager, Waitress

**Goal:** Allow chefs to claim orders, prepare food, and update order statuses.

**Preconditions:**
- Chef is logged in.
- At least one paid, unclaimed order is available.
- The order is in Pending status.

**Main Flow:**

1. Chef opens the shared order queue.
2. System displays unclaimed orders in FIFO order, with the oldest order first.
3. Chef selects the oldest unclaimed order.
4. Chef attempts to claim the order.
5. System checks whether the order has already been claimed.
6. System assigns the order to the chef.
7. System changes the order status to Being Prepared.
8. System starts the preparation timer.
9. Chef prepares the order.
10. Chef marks the order as Ready.
11. System updates the order status to Ready.
12. System notifies the waitress.
13. System updates the manager's dashboard.

**Alternative Flow A: Order Already Claimed**

1. Another chef claims the order before the current chef.
2. System informs the current chef that the order has already been taken.
3. System refreshes the shared queue.
4. Chef selects the next oldest unclaimed order.

**Alternative Flow B: Preparation Exceeds Expected Time**

1. System detects that the preparation time has exceeded the expected time.
2. System sends a late-order notification to the manager.
3. Manager reviews the situation and decides what action to take.
4. Chef continues preparing the order unless an authorized intervention changes the situation.

**Postconditions:**
- The order is assigned to a chef.
- The order status is Ready when preparation is completed.
- The waitress receives a notification.
- The manager can monitor the updated order status.

**Business Rules:**
- Chefs must claim the oldest unclaimed order first.
- An order can only be assigned to one chef.
- A chef may prepare multiple orders simultaneously.
- Each order has an independent preparation timer.
- Only the assigned chef can update the order to Ready.
### 5.3 Use Case: Deliver an Order

**Use Case ID:** UC-03

**Primary Actor:** Waitress

**Supporting Actors:** Chef, Manager, Customer

**Goal:** Ensure that prepared orders are assigned to available waitresses and delivered to the correct tables.

**Preconditions:**
- Waitress is logged in.
- An order has been marked as Ready by a chef.
- The order has not yet been assigned to another waitress.

**Main Flow:**

1. Chef marks an order as Ready.
2. System updates the order status to Ready.
3. System checks the availability of waitresses.
4. System identifies an available waitress.
5. System automatically assigns the ready order to that waitress.
6. System notifies the assigned waitress.
7. Waitress views the order details and table number.
8. Waitress delivers the food to the corresponding table.
9. Waitress marks the order as Delivered.
10. System updates the order status to Delivered.
11. System updates the manager's dashboard and customer's order-tracking page.
12. System marks the waitress as available for another delivery.

**Alternative Flow A: No Waitress Available**

1. System checks the availability of waitresses.
2. System finds that all waitresses are busy.
3. System keeps the ready order in the waiting queue.
4. When a waitress becomes available, the system assigns the oldest waiting ready order to that waitress.
5. The assigned waitress receives a notification.

**Postconditions:**
- The order is marked as Delivered.
- The customer can see the updated order status.
- The manager can monitor the delivery status.
- The waitress becomes available for another order.

**Business Rules:**
- Only the system can automatically assign ready orders to waitresses.
- A waitress cannot receive another delivery assignment while marked as busy.
- A waitress must mark an order as Delivered after completing delivery.
- Ready orders waiting for delivery are assigned in FIFO order.
- Only the assigned waitress can mark the order as Delivered.
### 5.4 Use Case: Manage Café Operations

**Use Case ID:** UC-04

**Primary Actor:** Manager

**Supporting Actors:** Customer, Chef, Waitress

**Goal:** Allow the manager to monitor café operations, manage staff and menu items, and handle customer complaints.

**Preconditions:**
- Manager has an active account.
- Manager is authenticated and logged in.

**Main Flow:**

1. Manager logs into the management dashboard.
2. System displays all current orders and their statuses.
3. Manager views the chef assigned to each order.
4. Manager monitors waitress assignments and availability.
5. System notifies the manager when an order exceeds its expected preparation time.
6. Manager reviews late-order notifications and decides what action to take.
7. Manager can add, edit, or deactivate staff accounts.
8. Manager can add, edit, or remove menu items.
9. Manager can update menu item prices, ingredients, and expected preparation times.
10. Manager can temporarily mark menu items as unavailable.
11. Manager reviews customer complaints.
12. Manager responds to customer complaints.
13. System notifies the customer when the manager submits a response.

**Alternative Flow A: Late Order**

1. System detects that an order has exceeded its expected preparation time.
2. System sends a notification to the manager.
3. Manager reviews the order and its assigned chef.
4. Manager decides what action is necessary.

**Alternative Flow B: Customer Complaint**

1. Customer submits a complaint.
2. System forwards the complaint to the manager.
3. Manager reviews the complaint.
4. Manager submits a response.
5. System updates the complaint status and notifies the customer.
6. Customer can view the manager's response and complaint status.

**Postconditions