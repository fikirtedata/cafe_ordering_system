# Café Ordering and Management System

## 1. Introduction

### 1.1 Purpose

The purpose of this project is to develop a digital café ordering and management system that allows customers to place orders using their mobile phones while enabling café staff to manage orders and daily operations through a shared platform.

### 1.2 Project Objectives

- Allow customers to browse a digital menu.
- Enable customers to place orders using table-specific QR codes.
- Allow chefs to receive, claim, and manage orders.
- Automatically assign ready orders to available waitresses.
- Allow customers to track their order status.
- Allow managers to monitor café operations.
- Enable customers to submit complaints and receive responses.
- Allow managers to manage menu items and staff accounts.

### 1.3 Project Scope

The first version of the system will be a mobile-first online application.

Customers will access the system by scanning QR codes assigned to café tables. Café staff will use their individual accounts to access interfaces appropriate to their roles.

The system will support customer ordering, payment processing, order preparation, food delivery, complaint handling, menu management, and staff management.

The following are outside the scope of the current version:

- Table occupancy management.
- Offline operation.
- Customer order history.
- Final payment service integration, which is still under investigation.

---

## 2. Overall Description

### 2.1 Product Perspective

The Café Ordering and Management System is an online application designed to support the ordering and operational activities of a café.

Customers interact with the system through their mobile phones by scanning QR codes placed on café tables.

The system connects customers, chefs, waitresses, and the manager through a shared platform. Each user interacts with the system according to their role and assigned permissions.

### 2.2 User Classes and Characteristics

The system has four main user classes.

#### 1. Customer

- Scans the QR code assigned to a café table.
- Views the digital menu.
- Selects food and drinks.
- Specifies quantities and special instructions.
- Reviews and confirms orders.
- Completes payment through the available payment method.
- Tracks active order status.
- Submits complaints.
- Views complaint status and manager responses.

#### 2. Chef

- Logs into the kitchen interface using an individual account.
- Views the shared queue of unclaimed orders.
- Claims the oldest unclaimed order.
- Prepares assigned orders.
- Prepares multiple orders simultaneously when possible.
- Marks completed orders as Ready.

#### 3. Waitress

- Logs into the system using an individual account.
- Receives automatically assigned ready orders.
- Views order details and table numbers.
- Delivers food to the correct tables.
- Marks orders as Delivered.

#### 4. Manager

- Logs into the management dashboard.
- Monitors all orders and their statuses.
- Monitors chef and waitress activities.
- Receives notifications about late orders.
- Reviews and responds to customer complaints.
- Adds, edits, and deactivates staff accounts.
- Adds, edits, and removes menu items.
- Updates item prices, ingredients, and preparation times.
- Manages menu item availability.

### 2.3 Operating Environment

- The system will operate as an online application.
- Customers will access it through mobile phone web browsers.
- Café staff will access role-specific interfaces through supported devices.
- An internet connection is required to use the system.

### 2.4 User Authentication and Access

- Customers will not be required to create accounts to browse the menu and place orders.
- Each staff member will have an individual account.
- Staff members must authenticate before accessing staff interfaces.
- The system will use role-based access control to restrict access according to user permissions.

---

## 3. Functional Requirements

### 3.1 Customer Requirements

- **FR-01:** The system shall allow customers to access the digital menu by scanning a table-specific QR code.
- **FR-02:** The system shall identify the table associated with the scanned QR code.
- **FR-03:** The system shall display available food and drink items.
- **FR-04:** The system shall allow customers to select menu items and specify quantities.
- **FR-05:** The system shall allow customers to add special instructions or customizations to selected items.
- **FR-06:** The system shall check the availability of selected items before order confirmation.
- **FR-07:** The system shall inform customers when selected items are unavailable.
- **FR-08:** The system shall remove unavailable items from the order and recalculate the total amount.
- **FR-09:** The system shall display an order summary and total amount before confirmation.
- **FR-10:** The system shall allow customers to confirm their orders.
- **FR-11:** The system shall initiate the payment process after order confirmation.
- **FR-12:** The system shall allow customers to retry payment when a payment attempt fails.
- **FR-13:** The system shall provide customers with confirmation after successful payment and order creation.
- **FR-14:** The system shall allow customers to track the status of their active orders.
- **FR-15:** The system shall allow customers to submit complaints.
- **FR-16:** The system shall allow customers to view complaint status and manager responses.

### 3.2 Chef Requirements

- **FR-17:** The system shall display a shared queue of paid, unclaimed orders.
- **FR-18:** The system shall display unclaimed orders in FIFO order, with the oldest order first.
- **FR-19:** The system shall allow chefs to claim the oldest unclaimed order.
- **FR-20:** The system shall assign a successfully claimed order to the chef who claimed it.
- **FR-21:** The system shall prevent more than one chef from successfully claiming the same order.
- **FR-22:** The system shall inform a chef when an order has already been claimed by another chef.
- **FR-23:** The system shall automatically change the order status to Being Prepared when a chef successfully claims it.
- **FR-24:** The system shall start an independent preparation timer for each claimed order.
- **FR-25:** The system shall allow a chef to prepare multiple orders simultaneously.
- **FR-26:** The system shall allow only the assigned chef to mark an order as Ready.

### 3.3 Waitress Requirements

- **FR-27:** The system shall check waitress availability when an order becomes Ready.
- **FR-28:** The system shall automatically assign a ready order to an available waitress.
- **FR-29:** The system shall notify the assigned waitress when an order is assigned.
- **FR-30:** The system shall display the assigned order details and table number to the waitress.
- **FR-31:** The system shall place ready orders in a waiting queue when no waitress is available.
- **FR-32:** The system shall assign the oldest waiting ready order when a waitress becomes available.
- **FR-33:** The system shall prevent a busy waitress from receiving another delivery assignment until the current order is marked as Delivered.
- **FR-34:** The system shall allow only the assigned waitress to mark an order as Delivered.

### 3.4 Manager Requirements

- **FR-35:** The system shall provide a dashboard displaying all orders and their current statuses.
- **FR-36:** The system shall display the chef assigned to each order.
- **FR-37:** The system shall display waitress assignments and availability.
- **FR-38:** The system shall notify the manager when an order exceeds its expected preparation time.
- **FR-39:** The system shall allow the manager to monitor staff activities.
- **FR-40:** The system shall allow the manager to add, edit, and deactivate staff accounts.
- **FR-41:** The system shall allow the manager to add, edit, and remove menu items.
- **FR-42:** The system shall allow the manager to update menu item prices, ingredients, and expected preparation times.
- **FR-43:** The system shall allow the manager to temporarily mark menu items as unavailable without deleting them.
- **FR-44:** The system shall allow the manager to review customer complaints.
- **FR-45:** The system shall allow the manager to submit responses to customer complaints.
- **FR-46:** The system shall notify customers when the manager submits a complaint response.

### 3.5 System Requirements

- **FR-47:** The system shall generate a unique order number for each successfully created order.
- **FR-48:** The system shall update order statuses and display the changes to authorized users.
- **FR-49:** The system shall maintain the order status throughout the ordering, preparation, and delivery process.
- **FR-50:** The system shall maintain complaint records and their current statuses.
- **FR-51:** The system shall restrict staff operations according to their assigned roles and permissions.

---

## 4. Non-Functional Requirements

### 4.1 Performance

- **NFR-01:** The system shall load the digital menu within 3 seconds under normal network conditions.
- **NFR-02:** The system shall update order status information for relevant users without unnecessary delay.

### 4.2 Security

- **NFR-03:** The system shall prevent unauthorized users from accessing customer and staff information.
- **NFR-04:** The system shall require staff authentication before granting access to staff interfaces.
- **NFR-05:** The system shall enforce role-based access control to prevent staff from performing unauthorized operations.

### 4.3 Reliability

- **NFR-06:** The system shall ensure that successfully paid orders are recorded accurately and are not lost because of transaction failures.
- **NFR-07:** The system shall handle failed payment transactions without sending unpaid orders to the chef queue.
- **NFR-08:** The system shall prevent duplicate order claims when multiple chefs attempt to claim the same order simultaneously.
- **NFR-09:** The system shall maintain consistent order and payment records.

### 4.4 Usability

- **NFR-10:** The system shall allow customers to browse the menu and place orders without creating an account or providing personal information.
- **NFR-11:** The system shall provide a simple, mobile-friendly interface that customers can navigate easily.
- **NFR-12:** The system shall provide clear feedback when an order or payment operation succeeds or fails.

### 4.5 Compatibility

- **NFR-13:** The customer interface shall support commonly used mobile web browsers.
- **NFR-14:** The staff interfaces shall be accessible through supported devices and web browsers.

---

## 5. Use Case Descriptions

### 5.1 Use Case: Place an Order

**Use Case ID:** UC-01

**Primary Actor:** Customer

**Supporting Actors:** Chef, Manager, External Payment Service (integration to be determined)

**Goal:** Allow customers to select food and drinks, confirm their orders, and complete payment.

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
10. System creates an order with the status Pending Payment.
11. System initiates the payment process.
12. Customer completes payment.
13. System verifies and records successful payment.
14. System changes the order status to Pending.
15. System generates a unique order number if one has not already been generated.
16. System adds the paid order to the shared chef queue.
17. System makes the order visible on the manager's dashboard.
18. System displays an order confirmation to the customer.

**Alternative Flow A: Unavailable Items**

1. System detects that one or more selected items are unavailable.
2. System informs the customer which items are unavailable.
3. System removes unavailable items from the order summary.
4. System recalculates the total amount.
5. Customer reviews the updated order.
6. Customer confirms the revised order.
7. The process continues from the payment stage.

**Alternative Flow B: Payment Failure**

1. Payment attempt fails.
2. System informs the customer that payment was unsuccessful.
3. System keeps the order in Pending Payment status.
4. Customer can retry payment.
5. After successful payment, the system records the payment and changes the order status to Pending.
6. The order enters the chef queue.

**Alternative Flow C: Item Becomes Unavailable Before Payment**

1. System detects that a selected item has become unavailable before payment is completed.
2. System informs the customer.
3. System removes the unavailable item.
4. System recalculates the total amount.
5. Customer reviews and confirms the revised order before continuing with payment.

**Postconditions:**
- A successfully paid order is saved in the system.
- The order has a unique order number.
- The order status is Pending.
- The chef can see the order in the shared queue.
- The manager can see the order on the management dashboard.

**Business Rules:**
- Only successfully paid orders enter the chef queue.
- Orders in the chef queue are displayed using FIFO (First In, First Out).
- Customers cannot modify or cancel confirmed orders.
- Only authorized staff can access staff interfaces.
- The system must verify payment success before changing an order to Pending.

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
5. System checks whether the order is still available.
6. System assigns the order to the chef.
7. System changes the order status to Being Prepared.
8. System starts the preparation timer.
9. Chef prepares the order.
10. Chef marks the order as Ready.
11. System updates the order status to Ready.
12. System makes the order available for waitress assignment.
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
- The order is assigned to one chef.
- The order status becomes Being Prepared when claimed.
- The preparation timer starts when the order is claimed.
- The order status becomes Ready when preparation is completed.
- The manager can monitor the updated order status.
- The order becomes available for waitress assignment.

**Business Rules:**
- Chefs must claim the oldest unclaimed order first.
- An order can only be assigned to one chef.
- The system must ensure that simultaneous claim attempts cannot assign the same order to multiple chefs.
- A chef may prepare multiple orders simultaneously.
- Each order has an independent preparation timer.
- Only the assigned chef can mark an order as Ready.
- The manager cannot manually change order statuses or reassign orders to another chef.

### 5.3 Use Case: Deliver an Order

**Use Case ID:** UC-03

**Primary Actor:** Waitress

**Supporting Actors:** Chef, Manager, Customer

**Goal:** Ensure that prepared orders are automatically assigned to available waitresses and delivered to the correct tables.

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
6. System marks the assigned waitress as busy.
7. System notifies the assigned waitress.
8. Waitress views the order details and table number.
9. Waitress delivers the food to the corresponding table.
10. Waitress marks the order as Delivered.
11. System updates the order status to Delivered.
12. System updates the manager's dashboard and customer's order-tracking page.
13. System marks the waitress as available for another delivery.

**Alternative Flow A: No Waitress Available**

1. System checks the availability of waitresses.
2. System finds that all waitresses are busy.
3. System keeps the ready order in the waiting queue.
4. When a waitress becomes available, the system assigns the oldest waiting ready order to that waitress.
5. System marks the waitress as busy.
6. The assigned waitress receives a notification.

**Postconditions:**
- The order is marked as Delivered.
- The customer can see the updated order status.
- The manager can monitor the delivery status.
- The waitress becomes available for another order.

**Business Rules:**
- Only the system can automatically assign ready orders to waitresses.
- A waitress cannot receive another delivery assignment while marked as busy.
- A waitress becomes available again after marking the current order as Delivered.
- Ready orders waiting for delivery are assigned in FIFO order.
- Only the assigned waitress can mark an order as Delivered.
- The manager cannot manually assign ready orders to waitresses or manually change delivery statuses.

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
2. System displays current orders and their statuses.
3. Manager views the chef assigned to each order.
4. Manager monitors waitress assignments and availability.
5. System notifies the manager when an order exceeds its expected preparation time.
6. Manager reviews late-order notifications and decides what action to take.
7. Manager adds, edits, or deactivates staff accounts when necessary.
8. Manager adds, edits, or removes menu items when necessary.
9. Manager updates menu item prices, ingredients, and expected preparation times.
10. Manager temporarily marks menu items as unavailable when necessary.
11. Manager reviews customer complaints.
12. Manager submits responses to customer complaints.
13. System updates the complaint status.
14. System notifies the customer when the manager submits a response.

**Alternative Flow A: Late Order**

1. System detects that an order has exceeded its expected preparation time.
2. System sends a notification to the manager.
3. Manager reviews the delayed order and its assigned chef.
4. Manager decides what action is necessary.
5. The order continues through its normal preparation process unless an authorized intervention changes the situation.

**Alternative Flow B: Customer Complaint**

1. Customer submits a complaint.
2. System forwards the complaint to the manager.
3. Manager reviews the complaint.
4. Manager submits a response.
5. System updates the complaint status.
6. System notifies the customer.
7. Customer views the manager's response and complaint status.

**Postconditions:**
- The manager can monitor current café operations.
- Staff account changes are saved.
- Menu changes are saved.
- Customer complaints and manager responses are recorded.
- Customers are notified when the manager responds to their complaints.

**Business Rules:**
- The manager can monitor all orders and their statuses.
- The manager can manage staff accounts and menu items.
- The manager can temporarily mark menu items as unavailable without deleting them.
- The manager cannot manually change order statuses.
- Only the assigned chef can mark an order as Ready.
- Only the assigned waitress can mark an order as Delivered.
- The manager cannot manually reassign orders to chefs.
- The manager cannot manually assign ready orders to waitresses.

---

## 6. Business Rules

The following business rules apply throughout the system.

### 6.1 Order Management

- **BR-01:** Every order must be associated with a valid café table.
- **BR-02:** Every successfully created order must have a unique order number.
- **BR-03:** Only successfully paid orders can enter the chef queue.
- **BR-04:** Customers cannot modify or cancel confirmed orders.
- **BR-05:** The system must maintain the current status of each order.

### 6.2 Chef Assignment

- **BR-06:** Chefs must claim orders in FIFO order, starting with the oldest unclaimed order.
- **BR-07:** Each order can only be assigned to one chef.
- **BR-08:** Only the assigned chef can mark an order as Ready.
- **BR-09:** Each claimed order must have its own preparation timer.

### 6.3 Waitress Assignment

- **BR-10:** Ready orders must be assigned automatically by the system.
- **BR-11:** A waitress can only receive another delivery assignment after completing the current delivery and marking it as Delivered.
- **BR-12:** If all waitresses are busy, ready orders must remain in the waiting queue.
- **BR-13:** The oldest waiting ready order must be assigned first when a waitress becomes available.
- **BR-14:** Only the assigned waitress can mark an order as Delivered.

### 6.4 Staff and Manager Permissions

- **BR-15:** Each staff member must have an individual account.
- **BR-16:** Staff members can only access functions permitted by their assigned roles.
- **BR-17:** The manager can monitor orders but cannot manually change their statuses.
- **BR-18:** The manager cannot manually reassign orders to chefs or manually assign ready orders to waitresses.
- **BR-19:** The manager is responsible for managing staff accounts, menu items, and customer complaints.

---

## 7. Order Status Lifecycle

The system shall maintain the following order statuses:

| Status | Description |
|---|---|
| Pending Payment | Customer has confirmed the order, but payment has not yet succeeded. |
| Pending | Payment is successful, and the order is waiting for a chef to claim it. |
| Being Prepared | A chef has successfully claimed the order and started preparation. |
| Ready | The chef has completed preparation, and the order is waiting for delivery or has been assigned to a waitress. |
| Delivered | The waitress has delivered the order to the customer. |

### Order Status Sequence

Pending Payment → Pending → Being Prepared → Ready → Delivered

A failed payment keeps the order in Pending Payment until payment succeeds.

---

## 8. Assumptions and Constraints

### 8.1 Assumptions

- Each café table has a unique QR code.
- Customers have access to mobile phones and an internet connection.
- Café staff have access to supported devices and an internet connection.
- The café has at least one manager, one chef, and one waitress account.
- Each menu item has an expected preparation time.
- The system can identify whether a waitress is available or busy.

### 8.2 Constraints and Undecided Items

- The system requires an internet connection.
- The first version will not support offline operation.
- Table occupancy management is excluded from the current version.
- Payment integration and the specific payment provider are still under investigation.
- The exact payment method and payment interface will be decided during a later design stage.