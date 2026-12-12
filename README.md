# QueueLess AU
### Campus Food Ordering & Queue Management System

**A Flutter-based campus food ordering platform for Air University, Main Campus, Islamabad.**

---

## 1. Project Overview

QueueLess AU is a campus-focused food ordering and queue management application designed to make food ordering easier and more convenient for students and faculty members.

Instead of physically visiting different food outlets to check menus, prices, food availability and queues, users can access this information through one centralized platform.

The application connects campus customers with individual food vendors and allows vendors to manage their menus, stock and incoming orders.

**Our goal:** Reduce unnecessary waiting, simplify food ordering and improve the campus dining experience.

## 2. Problem Statement

Students and faculty members often face several difficulties when purchasing food on campus:

- They have to physically visit outlets to check available food items.
- Menu prices and daily availability are not always known beforehand.
- They may waste time waiting in queues.
- They cannot easily compare the available food options across campus outlets.
- Vendors may find it difficult to manage incoming orders efficiently.
- Customers may not know whether seating is available.

QueueLess AU aims to address these problems through a centralized digital platform.

## 3. Proposed Solution

QueueLess AU provides a shared platform where campus customers can:

- Explore different campus food outlets.
- Browse food menus and prices.
- Check item availability and stock status.
- Add food items to a shopping cart.
- Place orders in advance.
- View their order status.
- Check available and occupied tables.

Vendors receive a dedicated dashboard to manage food items, stock and customer orders.

## 4. Target Users

| User | Responsibilities |
|---|---|
| Student | Browse outlets, order food and track orders |
| Faculty | Browse outlets, order food and track orders |
| Vendor | Manage menu, stock and incoming orders |
| Administrator | Manage platform access and outlet information |

The initial implementation focuses on the student and vendor workflows. Faculty access can use the customer workflow, with specialized delivery functionality planned for a future version.

## 5. Core Features

### Customer Features
- User registration and login.
- Browse available food outlets.
- View menus and item prices.
- View food availability.
- Add and remove cart items.
- Place food orders.
- View order history and status.
- View seating availability.

### Vendor Features
- Vendor login.
- Add new menu items.
- Edit food item details and prices.
- Update stock and availability.
- View incoming customer orders.
- Accept or reject orders.
- Update order preparation status.
- Manage table availability.

### Administrator Features
- Manage outlet information.
- Manage platform users and access.
- Monitor the overall system.

Administrator functionality will be kept limited in the initial academic version.

## 6. Technology Stack

| Technology | Purpose |
|---|---|
| Flutter | Cross-platform application development |
| Dart | Programming language |
| Firebase Authentication | User authentication |
| Cloud Firestore | Cloud database |
| Provider | Application state management |
| Git | Local version control |
| GitHub | Remote repository and collaboration |
| Visual Studio Code | Development environment |

### Why Flutter?

Flutter allows us to build Android and Web applications using a shared Dart codebase.

### Why Firebase?

Firebase provides authentication and cloud database services without requiring us to build and maintain a separate server for the initial version.

### Why Git and GitHub?

Git tracks changes in our code, while GitHub stores the repository online and supports collaboration, code reviews and project documentation.

## 7. Application Workflow

### Customer Workflow

1. User opens QueueLess AU.
2. User registers or logs in.
3. User browses campus outlets.
4. User selects an outlet.
5. User explores its menu.
6. User adds food items to the cart.
7. User confirms the order.
8. The order is saved in the database.
9. Vendor receives the order.
10. Vendor updates the order status.
11. Customer views the latest status.

### Vendor Workflow

1. Vendor logs in.
2. Vendor opens the dashboard.
3. Vendor manages food items and stock.
4. Vendor views incoming orders.
5. Vendor accepts or rejects an order.
6. Vendor prepares the order.
7. Vendor marks it as ready.

## 8. Order Status Lifecycle

The initial order lifecycle is:

`Placed → Accepted → Preparing → Ready → Completed`

An order may also be rejected by the vendor.

Each status represents a different stage of order processing.

## 9. Project Scope

### Included in the Initial Version

- Flutter Web application.
- Flutter Android project configuration.
- Firebase Authentication.
- Firestore database.
- Customer and vendor workflows.
- Menu and stock management.
- Shopping cart.
- Order placement and tracking.
- Basic seating availability management.

### Future Enhancements

- Faculty delivery to campus locations.
- Online payment integration.
- GPS and campus maps.
- QR-based table check-in.
- Push notifications.
- Intelligent queue and preparation-time estimation.
- Advanced analytics.
- Multiple campus support.

## 10. System Architecture

The application follows a simple layered and feature-oriented structure.

- **Presentation Layer:** Screens, widgets and user interactions.
- **State Management Layer:** Manages changing application state.
- **Service Layer:** Handles Firebase and external service operations.
- **Data Layer:** Models and repositories responsible for accessing application data.

This separation improves organization, maintainability and testability.

## 11. Repository Structure

```text
queueless_au/
│
├── android/
├── web/
├── test/
│
├── lib/
│   ├── main.dart
│   ├── app.dart
│   │
│   ├── core/
│   │   ├── constants/
│   │   ├── theme/
│   │   └── utils/
│   │
│   ├── models/
│   │
│   ├── services/
│   │
│   ├── providers/
│   │
│   ├── features/
│   │   ├── authentication/
│   │   ├── customer/
│   │   ├── vendor/
│   │   ├── outlets/
│   │   ├── menu/
│   │   ├── cart/
│   │   ├── orders/
│   │   └── seating/
│   │
│   └── shared/
│       └── widgets/
│
├── docs/
│   └── MASTER_GUIDE.md
│
├── pubspec.yaml
├── README.md
└── .gitignore
```

This structure is our planned organization. We will create folders as the corresponding features are implemented.

## 12. Development Status

**Current status:** Initial project setup completed.

| Milestone | Status |
|---|---|
| Flutter installation | Completed |
| Flutter project creation | Completed |
| Initial Web app test | Completed |
| Local Git initialization | Completed |
| GitHub repository creation | Completed |
| Initial code push | Completed |
| Project documentation | In progress |
| Firebase integration | Pending |
| Authentication | Pending |
| Customer features | Pending |
| Vendor features | Pending |
| Testing and final demo | Pending |

## 13. How to Run the Project

### Prerequisites

- Flutter SDK
- Dart SDK (included with Flutter)
- Visual Studio Code
- Git
- Google Chrome for Web testing

### Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/QueueLess-AU.git
```

Replace `YOUR-USERNAME` with the GitHub account username.

### Open the Project

```bash
cd QueueLess-AU
code .
```

### Install Dependencies

```bash
flutter pub get
```

### Run on Web

```bash
flutter run -d chrome
```

### Run Tests

```bash
flutter test
```

Android execution additionally requires a correctly configured Android SDK and a suitable emulator or physical device.

## 14. Project Team

Developed as an academic Mobile Computing project at Air University, Islamabad.

**Course:** Mobile Computing

**Development Environment:** Flutter, Dart, Firebase, VS Code and GitHub.

## 15. Academic Disclaimer

QueueLess AU is an academic project prototype. It is not an officially deployed Air University food ordering service.

Actual campus deployment would require approval and cooperation from the university and participating food vendors.

---

**QueueLess AU — Less Waiting, Easier Ordering.**