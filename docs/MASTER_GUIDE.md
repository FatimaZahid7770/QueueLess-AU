# QueueLess AU — MASTER PROJECT GUIDE
## Development Roadmap, Architecture, Concepts and Viva Handbook

**Project:** QueueLess AU  
**Course:** Mobile Computing  
**Platform:** Flutter Web + Android  
**Backend:** Firebase  
**Repository:** QueueLess-AU  
**Development approach:** Minimum Viable Product (MVP)

---

# PART 1 — UNDERSTANDING THE PROJECT

## 1. What Are We Building?

QueueLess AU is a campus food ordering and queue management application.

Imagine you are a student at Air University.

You have a short break between lectures and want to buy something to eat.

Normally:
1. You walk to a food outlet.
2. You check the menu.
3. You ask about prices.
4. You discover that your preferred item is unavailable.
5. You wait in a queue.
6. You finally receive your food.

QueueLess AU aims to simplify this process.

You open the application, select an outlet, check its menu, place an order and monitor its progress.

The vendor receives the order through a separate dashboard.

This is the main problem our application solves.

## 2. Main Objectives

1. Centralize campus food outlet information.
2. Make menus and prices accessible.
3. Display food availability.
4. Allow customers to place orders.
5. Help vendors manage orders digitally.
6. Reduce unnecessary waiting.
7. Display basic seating availability.

## 3. What Is an MVP?

MVP means Minimum Viable Product.

It is the smallest working version of a product that provides its main value.

We have one week, so we will prioritize:

- Working authentication.
- Working customer interface.
- Working vendor interface.
- Working database.
- Working ordering process.
- Basic seating management.

We will not attempt to implement every advanced idea.

A working, understandable project is better than a large project full of incomplete features.

---

# PART 2 — TECHNOLOGY AND CONCEPTS

## 4. Flutter

Flutter is a UI development framework created by Google.

It allows developers to create applications for different platforms using one codebase.

We will use Flutter for:
- Android.
- Web.

### Important Flutter concepts

**Widget:** Almost everything visible in Flutter is a widget.

Examples:
- Text
- Button
- Image
- Column
- Row
- Scaffold
- TextField

**StatelessWidget:** A widget that does not manage changing internal state.

Example: A heading that remains the same.

**StatefulWidget:** A widget that manages changing state.

Example: A counter or a screen with changing input.

**Scaffold:** Provides the basic visual structure of a screen, including an app bar and body.

**MaterialApp:** The root widget that configures the Material Design application.

## 5. Dart

Dart is the programming language used by Flutter.

Concepts we will use:

- Variables.
- Data types.
- Functions.
- Classes and objects.
- Constructors.
- Lists and maps.
- Null safety.
- Async and await.
- Futures.
- Exception handling.
- Inheritance and abstraction.

Example:

```dart
class FoodItem {
  String name;
  int price;
  int stock;

  FoodItem({
    required this.name,
    required this.price,
    required this.stock,
  });
}
```

This class represents one food item.

An object could represent:

- Name: Burger
- Price: 450
- Stock: 10

We will create similar models for users, outlets and orders.

## 6. Firebase

Firebase is a collection of cloud development services.

We will primarily use two services.

### Firebase Authentication

Responsible for user authentication.

It helps us:
- Register users.
- Log users in.
- Log users out.
- Identify authenticated users.

### Cloud Firestore

A cloud-hosted NoSQL database.

It stores application data.

Examples:
- User profiles.
- Food outlets.
- Menu items.
- Orders.
- Seating information.

### SQL vs NoSQL

Traditional SQL databases organize information into tables with rows and columns.

Firestore organizes information into collections and documents.

Example:

Collection: `menuItems`

Document:

```json
{
  "name": "Chicken Burger",
  "price": 450,
  "stock": 10,
  "available": true
}
```

This document represents one menu item.

Important: Firestore is not a traditional relational SQL database.

## 7. State Management

State means the current data or condition of an application.

Example:

Your cart initially contains zero items.

After adding a burger:

- Cart item count becomes 1.
- Cart total becomes 450.
- Cart screen updates.

The changing cart information is application state.

### Provider

Provider helps share and update state across widgets.

We plan to use it for the shopping cart.

### Riverpod

Riverpod is another state management solution.

It can manage asynchronous data and application state.

We will only introduce it if time and course requirements justify it.

We should avoid using multiple state management systems for the same feature.

## 8. Git and GitHub

### Git

Git is a version control system.

It records changes made to project files.

Imagine saving different checkpoints while developing an application.

If a new change breaks something, Git helps us inspect or return to an earlier version.

### GitHub

GitHub is an online platform for hosting Git repositories.

It allows developers to:
- Store project code.
- Collaborate.
- Review changes.
- Create branches.
- Submit pull requests.
- Track project progress.

### Important Git terminology

**Repository:** A project tracked by Git.

**Commit:** A saved checkpoint containing changes.

**Branch:** An independent line of development.

**Main:** The primary branch.

**Remote:** A linked online repository.

**Push:** Send local commits to GitHub.

**Pull:** Retrieve changes from the remote repository.

**Clone:** Download a repository to your computer.

**Pull Request:** A request to review and merge changes from one branch into another.

### Our Git workflow

```text
Edit code
   |
   v
git status
   |
   v
git add .
   |
   v
git commit -m "Description"
   |
   v
git push
   |
   v
GitHub updated
```

### Commands to remember

```bash
git status
```

Check the working tree.

```bash
git add .
```

Stage changes.

```bash
git commit -m "message"
```

Save a checkpoint.

```bash
git push
```

Upload commits.

```bash
git pull
```

Download and integrate remote changes.

```bash
git branch
```

List branches.

```bash
git log --oneline
```

View recent commits.

---

# PART 3 — SYSTEM ARCHITECTURE

## 9. How the Application Works

Our simplified architecture:

```text
              USER
                |
                v
         FLUTTER APPLICATION
                |
                v
         PRESENTATION LAYER
       Screens and UI Widgets
                |
                v
        STATE MANAGEMENT
             Provider
                |
                v
          SERVICE LAYER
      Authentication / Database
                |
                v
          FIREBASE SERVICES
          /             \
         v               v
   Firebase Auth    Cloud Firestore
```

### Presentation Layer

Responsible for what users see.

Examples:
- Login screen.
- Home screen.
- Menu screen.
- Cart screen.
- Vendor dashboard.

### State Management Layer

Responsible for changing and sharing application state.

Example: Updating the cart total when an item is added.

### Service Layer

Responsible for communicating with Firebase.

Examples:
- Authentication service.
- Menu service.
- Order service.

### Database

Stores the persistent application data.

## 10. Role-Based Access

The application has different types of users.

### Student

Can:
- Browse outlets.
- View menus.
- Add items to cart.
- Place orders.
- View order status.

### Faculty

Uses the customer workflow in the initial version.

Faculty-specific delivery is a future enhancement.

### Vendor

Can:
- Manage menu items.
- Update stock.
- View incoming orders.
- Update order status.
- Update seating availability.

### Administrator

Responsible for managing users and outlets.

The initial prototype will keep administrative functions limited.

Important security rule:

A user must not be able to make themselves a vendor merely by changing a value in their own profile. Role assignment must be controlled by trusted administrative processes and enforced by database security rules.

---

# PART 4 — DATABASE DESIGN

## 11. Firestore Collections

We will start with a small database design.

### Collection 1: users

Stores user profiles.

Example document:

```json
{
  "name": "Student Name",
  "email": "student@example.com",
  "role": "student"
}
```

### Collection 2: outlets

Stores food outlet information.

Example:

```json
{
  "name": "Campus Cafe",
  "description": "Main campus food outlet",
  "active": true
}
```

### Collection 3: menuItems

Stores individual food items.

Example:

```json
{
  "name": "Chicken Burger",
  "price": 450,
  "stock": 10,
  "outletId": "outlet_001",
  "available": true
}
```

### Collection 4: orders

Stores customer orders.

Example:

```json
{
  "customerId": "user_001",
  "outletId": "outlet_001",
  "total": 900,
  "status": "placed",
  "paymentMethod": "cash",
  "createdAt": "server timestamp"
}
```

Order items should also store snapshots of their names and prices at purchase time. This prevents old orders from changing when a vendor edits the current menu.

### Collection 5: tables

Stores seating information.

Example:

```json
{
  "outletId": "outlet_001",
  "tableNumber": 1,
  "occupied": false
}
```

These are our starting collections, not an unchangeable final schema.

## 12. Relationships Between Data

An outlet can have multiple menu items.

A customer can place multiple orders.

An order can contain multiple food items.

An outlet can manage multiple tables.

Conceptually:

```text
OUTLET
  |
  |---- MENU ITEM 1
  |---- MENU ITEM 2
  |---- MENU ITEM 3
  |
  |---- TABLE 1
  |---- TABLE 2

CUSTOMER
  |
  |---- ORDER 1
  |---- ORDER 2
```

Firestore is NoSQL, so we will use document IDs and references such as `outletId` and `customerId` to connect related records.

## 13. Important Database Concepts

**CRUD operations:**

- Create: Add a record.
- Read: Retrieve a record.
- Update: Modify a record.
- Delete: Remove a record.

Example:

A vendor adds a burger: Create.

A student views the burger: Read.

A vendor changes its price: Update.

A vendor removes the item: Delete.

**Real-time updates:**

Firestore listeners can notify the application when data changes.

For example, when a vendor updates an order status, the customer screen can receive the updated status.

**Security Rules:**

Rules control which users can read and write database documents.

We must not rely only on hiding buttons in Flutter. Database access must also be protected.

---

# PART 5 — APPLICATION FEATURES

## 14. Authentication Module

Purpose: Identify the user.

Screens:
- Login.
- Registration.
- Logout.

Basic workflow:

```text
Open App
   |
   v
Login / Register
   |
   v
Firebase Authentication
   |
   v
Check User Role
   |
   +------ Student Dashboard
   |
   +------ Vendor Dashboard
```

## 15. Customer Module

Screens:
- Home.
- Outlet list.
- Menu.
- Food details.
- Cart.
- Checkout.
- My orders.
- Order tracking.

## 16. Vendor Module

Screens:
- Vendor dashboard.
- Manage menu.
- Add food item.
- Edit food item.
- Manage stock.
- Incoming orders.
- Update order status.
- Manage tables.

## 17. Cart Module

The cart temporarily stores the customer's selected food items.

Example:

| Item | Quantity | Price |
|---|---:|---:|
| Burger | 2 | 450 |
| Fries | 1 | 200 |

Total:

`(2 × 450) + (1 × 200) = 1100`

Initial business rule:

One cart can contain items from only one outlet.

This keeps order processing simple.

## 18. Order Management

Our initial order lifecycle:

```text
       PLACED
          |
          v
       ACCEPTED
          |
          v
       PREPARING
          |
          v
         READY
          |
          v
       COMPLETED
```

An order can also be rejected.

Only valid status transitions should be permitted.

For the academic prototype, we will implement and test the main status workflow.

A production deployment should validate order updates and stock changes through trusted backend logic rather than trusting the customer's device.

## 19. Seating Management

The vendor can manually update the status of tables.

Example:

Total tables: 10

Occupied tables: 6

Available tables: 4

Formula:

`Available Tables = Total Tables - Occupied Tables`

Occupancy percentage:

`(Occupied Tables / Total Tables) × 100`

For the initial version, we will use manual updates rather than camera detection or complicated QR-based tracking.

---

# PART 6 — SOFTWARE ENGINEERING CONCEPTS

## 20. Object-Oriented Programming

We will use OOP throughout the application.

### Class

A blueprint for creating objects.

Example:

`FoodItem`

### Object

An instance of a class.

Example:

A particular chicken burger.

### Encapsulation

Keeping related data and behavior together while controlling access.

### Inheritance

One class can inherit properties and methods from another.

### Polymorphism

Different implementations can be used through a common interface.

### Abstraction

Showing essential functionality while hiding implementation details.

## 21. SOLID Principles

SOLID helps make software easier to maintain.

### S — Single Responsibility Principle

A class should have one main responsibility.

Bad example: One class handles authentication, cart calculations, orders and menu management.

Better:
- AuthService handles authentication.
- MenuService handles menu operations.
- OrderService handles order operations.
- CartProvider manages cart state.

### O — Open/Closed Principle

Software should be open for extension but closed for unnecessary modification.

Example:

We should be able to add another payment method later without rewriting the entire checkout screen.

### L — Liskov Substitution Principle

An implementation of an abstraction should be usable wherever that abstraction is expected without breaking behavior.

### I — Interface Segregation Principle

Prefer small, focused interfaces instead of forcing classes to implement methods they do not need.

### D — Dependency Inversion Principle

High-level application logic should depend on abstractions rather than tightly depending on specific implementations.

We will apply these principles where useful, not add unnecessary layers just to claim that we used SOLID.

---

# PART 7 — DEVELOPMENT PHASES

## 22. Our One-Week Roadmap

### PHASE 1 — Project Setup and GitHub

**Goal:** Establish the development environment.

Tasks:
- Install and verify Flutter.
- Create Flutter project.
- Run default application.
- Initialize Git.
- Create GitHub repository.
- Connect local repository.
- Create project documentation.

Status: Initial setup completed.

### PHASE 2 — Project Structure and UI Foundation

**Goal:** Organize the code and create the basic interface.

Tasks:
- Create folders.
- Configure MaterialApp.
- Set application theme.
- Create navigation.
- Build login screen.
- Build registration screen.

### PHASE 3 — Firebase Integration

**Goal:** Connect the application to the backend.

Tasks:
- Create Firebase project.
- Register Flutter app.
- Configure Firebase.
- Add Firebase dependencies.
- Connect Firebase Authentication.
- Enable Cloud Firestore.
- Test database connection.

### PHASE 4 — Authentication and User Roles

**Goal:** Make login and role-based navigation work.

Tasks:
- Register user.
- Login user.
- Logout user.
- Store user profile.
- Identify user role.
- Display the correct dashboard.

### PHASE 5 — Customer Features

**Goal:** Implement the food ordering experience.

Tasks:
- Display outlets.
- Display menu items.
- Show prices.
- Show availability.
- Add items to cart.
- Calculate total.
- Place order.
- View order status.

### PHASE 6 — Vendor Features

**Goal:** Allow vendors to manage their outlet.

Tasks:
- Vendor dashboard.
- Add menu item.
- Edit menu item.
- Delete menu item.
- Update stock.
- Display incoming orders.
- Update order status.

### PHASE 7 — Seating, Testing and Finalization

**Goal:** Make the application ready for demonstration.

Tasks:
- Display available tables.
- Update occupied tables.
- Test customer workflow.
- Test vendor workflow.
- Fix errors.
- Prepare final GitHub repository.
- Prepare project report.
- Prepare viva questions and answers.

---

# PART 8 — TESTING

## 23. What Must We Test?

### Authentication Testing

- Can a user register?
- Can a registered user log in?
- Can a user log out?
- Does the correct dashboard open?

### Menu Testing

- Can the vendor add an item?
- Can the vendor edit an item?
- Does the customer see the item?
- Does the updated price appear?

### Cart Testing

- Can the user add an item?
- Can the user remove an item?
- Does the total calculate correctly?
- Can the user mix items from different outlets? No, not in our initial version.

### Order Testing

- Can a customer place an order?
- Can the vendor see it?
- Can the vendor update its status?
- Does the customer see the updated status?

### Seating Testing

- Does the occupied count update?
- Does the available count calculate correctly?

---

# PART 9 — GITHUB DEVELOPMENT WORKFLOW

## 24. Our Branching Strategy

For a small academic project, we will use a simple main branch workflow initially.

```text
main
 |
 |---- Initial project
 |
 |---- Authentication
 |
 |---- Customer features
 |
 |---- Vendor features
 |
 |---- Testing and finalization
```

If multiple team members are contributing, each person should use a separate feature branch.

Example:

`feature/authentication`

`feature/customer-menu`

`feature/vendor-dashboard`

A contributor pushes their branch and creates a Pull Request.

The repository owner reviews and merges the changes into `main`.

## 25. Our Daily Git Routine

Before starting:

```bash
git pull origin main
```

After completing a small feature:

```bash
git status
git add .
git commit -m "Describe completed feature"
git push
```

Never commit:
- Passwords.
- Private API keys.
- Firebase service account private keys.
- Personal credentials.

Firebase configuration files should be handled carefully, and database access must be protected through security rules.

---

# PART 10 — VIVA PREPARATION

## 26. Questions You Must Be Able to Answer

### Project Questions

1. What is QueueLess AU?
2. What problem does it solve?
3. Who are its users?
4. What makes it different from a normal food ordering app?
5. What are its main modules?
6. What is its future scope?

### Flutter Questions

1. What is Flutter?
2. What is Dart?
3. What is a widget?
4. Difference between StatelessWidget and StatefulWidget?
5. What is Scaffold?
6. What is MaterialApp?
7. What is navigation?
8. What is state management?

### Firebase Questions

1. What is Firebase?
2. What is Firebase Authentication?
3. What is Cloud Firestore?
4. Difference between SQL and NoSQL?
5. What is a collection?
6. What is a document?
7. What are CRUD operations?
8. What are Firestore Security Rules?

### Programming Questions

1. What is OOP?
2. What are classes and objects?
3. What is encapsulation?
4. What is inheritance?
5. What is polymorphism?
6. What is abstraction?
7. What are SOLID principles?
8. What is asynchronous programming?

### Git and GitHub Questions

1. What is Git?
2. What is GitHub?
3. What is a repository?
4. What is a commit?
5. What is a branch?
6. Difference between push and pull?
7. What is a Pull Request?
8. Why do we use version control?

---

# PART 11 — RULES FOR OUR DEVELOPMENT

## 27. Development Rules

1. Build the simplest working version first.
2. Understand every file before using it.
3. Do not add unnecessary packages.
4. Do not copy code without understanding it.
5. Test each feature before moving forward.
6. Commit after completing meaningful features.
7. Keep GitHub updated.
8. Never expose passwords or private credentials.
9. Do not claim a feature works unless we have tested it.
10. Prepare for viva alongside development.

## 28. Final Project Deliverables

By submission, we aim to have:

- Working Flutter application.
- Android project configuration.
- Web application.
- Firebase Authentication.
- Firestore database.
- Customer dashboard.
- Vendor dashboard.
- Menu management.
- Cart and order functionality.
- Basic seating management.
- GitHub repository.
- README documentation.
- Architecture and database diagrams.
- Testing evidence.
- Final project report.
- Viva preparation notes.

---

# FINAL DEVELOPMENT PHILOSOPHY

We are not trying to build a commercial food delivery company in seven days.

We are building a functional academic prototype that demonstrates:

- Mobile and cross-platform application development.
- Dart and Flutter programming.
- Database integration.
- Authentication.
- State management.
- Object-oriented programming.
- Software engineering principles.
- Git and GitHub collaboration.

**Every feature we implement should have a purpose, every concept should be understood, and every part of the project should be explainable in the viva.**

**QueueLess AU — Less Waiting, Easier Ordering.**