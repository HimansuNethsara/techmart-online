<h1 align="center">🛒 TechMart Online</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Java_17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 17" />
  <img src="https://img.shields.io/badge/Jakarta_EE_10-005C9E?style=for-the-badge&logo=eclipse-ee4j&logoColor=white" alt="Jakarta EE" />
  <img src="https://img.shields.io/badge/EclipseLink-59666C?style=for-the-badge&logo=eclipse&logoColor=white" alt="EclipseLink" />
  <img src="https://img.shields.io/badge/MySQL-00000F?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/Payara_6.2025.11-005C9E?style=for-the-badge&logo=payara&logoColor=white" alt="Payara 6" />
</p>

<p align="center">
  <strong>TechMart Online</strong> is a full-stack Jakarta EE e-commerce web application for browsing products, managing carts and orders, and administering inventory. It demonstrates enterprise design patterns, JMS asynchronous messaging, and JSP-based server-side rendering.
</p>

---

## 📖 Overview

**TechMart Online** is a monolithic, server-rendered Jakarta EE application designed to simulate a real-world e-commerce platform. It handles the complete shopping lifecycle—from product catalog browsing and persistent cart management to checkout processing and order history.

The backend leverages the full power of Jakarta EE, utilizing Stateless, Stateful, Singleton, and Message-Driven EJBs, backed by a MySQL database and asynchronous JMS queues for order processing.

## ✨ Key Features

### 🛍️ Customer Shopping
- Registration, login, and user authentication with HTTP session-based access management.
- Dynamic product catalog with category browsing and search.
- Persistent shopping cart (add, update, remove items).
- Seamless checkout process, order history, and pending-order cancellation.

### 📦 Inventory & Admin
- Comprehensive warehouse-based stock management and reorder thresholds.
- **Automated JMS Messaging:** Automatic stock deduction after checkout and low-stock notifications.
- Singleton inventory cache for optimized performance.
- Dedicated admin dashboard for product management, customer viewing, and live performance metrics.

### ⚙️ Enterprise Components & Design Patterns

| Component | Implementation |
| :--- | :--- |
| **Stateful EJB** | `ShoppingCartServiceBean` (Manages cart state and checkout) |
| **Stateless EJB** | `ProductCatalogServiceBean`, `OrderDao`, `CustomerDao` |
| **Singleton EJB** | `InventoryCacheServiceBean` |
| **Message-Driven Bean** | `OrderProcessingMDB`, `LowStockAlertMDB` |
| **Servlet Filter** | Request monitoring and performance tracking |
| **JMS Queue** | `jms/OrderProcessingQueue` |
| **JMS Topic** | `jms/LowStockTopic` |

## 📨 JMS Checkout Workflow

The application utilizes asynchronous messaging to decouple the checkout process from inventory management:

| Component | Responsibility |
| :--- | :--- |
| **`OrderProcessingQueue`** | JMS Queue for handling asynchronous inventory deduction. |
| **`OrderProcessingMDB`** | Message-Driven Bean that consumes messages from the queue and deducts stock via the `InventoryCacheServiceBean`. |
| **`LowStockTopic`** | JMS Topic for publishing low-stock events when inventory falls below thresholds. |
| **`LowStockAlertMDB`** | Message-Driven Bean that listens to the topic and generates admin alerts. |

### Transactional Behavior & Failure Handling

The checkout process is divided into **two distinct stages**:

1.  **Synchronous Stage (Stateful EJB):** When the user initiates checkout, the `@Stateful ShoppingCartServiceBean` handles the transaction synchronously. It creates the order in the database using `orderDao.placeOrder()` and then sends a message to the `OrderProcessingQueue`. 
2.  **Asynchronous Stage (MDB):** The `@MessageDriven OrderProcessingMDB` consumes the message and executes the inventory deduction using container-managed transactions (default `REQUIRED`).

**Important:** The order creation happens synchronously before the message is sent. If the MDB fails to process the message, the order still exists in the database, but the stock is not deducted. Furthermore, if the messaging provider redelivers the message, the MDB will deduct the stock again, leading to **double deduction**. In a production system, idempotent processing (checking if the stock deduction for this order ID has already occurred) and a Dead Letter Queue (DLQ) strategy would be essential.

## 🛠️ Technology Stack

| Category | Technologies |
| :--- | :--- |
| **Backend** | Java 17, Jakarta EE 10, EJB, JMS, JPA, EclipseLink |
| **Frontend** | JSP, JSTL, HTML5, CSS, Vanilla JS, Gson |
| **Database** | MySQL 8.0 (Connector/J 8.4) |
| **Server** | Payara 6.2025.11 (Developer tested environment) |
| **Testing** | JUnit 5.10, Mockito 5.11, Arquillian, JMeter |

> ⚠️ **Security Notice:** This project was built for educational purposes. **Customer and Admin passwords are currently stored and compared in plaintext in the database.** Never use real or reused passwords with this application. See "Future Enhancements" for production security requirements.

## 📸 System Showcase

| Customer Catalog | Shopping Cart |
| :---: | :---: |
| <img src="assets/catalog-page.png" alt="Catalog"> | <img src="assets/shopping-cart-page.png" alt="Cart"> |

| Admin Dashboard | Admin Login |
| :---: | :---: |
| <img src="assets/admin-dashboard.png" alt="Admin Dashboard"> | <img src="assets/admin-login-page.png" alt="Admin Login"> |

## 🗄️ Database Schema

The database (`techmart_online`) utilizes JPA entities with the following core relationships:

- **Customer** → **Cart** (One-to-One)
- **Customer** → **CustomerOrder** (One-to-Many)
- **Category** → **Product** (One-to-Many)
- **Cart** → **CartItem** (One-to-Many)
- **CustomerOrder** → **OrderItem** (One-to-Many)

**Inventory Relationship:**
A **Product** can be stored across multiple **Warehouses**, while each **Warehouse** can contain multiple **Products**. The `Inventory` entity manages this many-to-many relationship and stores warehouse-specific stock quantities and reorder thresholds.

**Entity-Relationship Diagram:**
<p align="center">
  <img src="assets/er-diagram.png" width="800" alt="ER Diagram">
</p>

## 🏗️ System Architecture

1. **Client Layer:** JSP views served to the browser.
2. **Controller Layer (Servlets):** Intercepts HTTP requests, enforces session checks, and routes to EJBs.
3. **Business Layer (EJBs):**
    - *Stateful (`ShoppingCartServiceBean`):* Manages shopping cart state, executes `checkout()`, creates the order synchronously, and dispatches the JMS message.
    - *Stateless:* Handles general business logic and data access (e.g., `ProductCatalogServiceBean`, `OrderDao`).
    - *Singleton (`InventoryCacheServiceBean`):* Maintains the inventory cache and handles stock adjustments.
    - *Message-Driven (`OrderProcessingMDB`):* Consumes JMS messages and triggers the `InventoryCacheServiceBean` to deduct stock.
4. **Data Layer (JPA/EclipseLink):** Manages transactional persistence to MySQL via the `jdbc/TechMartDS` datasource.

## ⚙️ Setup & Deployment

### Prerequisites
- **JDK 17**
- **MySQL Server 8.0**
- **Payara Server 6.2025.11** 
- **Maven**

### 1. Database Setup
1. Create a MySQL database named `techmart_online`.
2. Ensure you have a database user with the correct privileges.

### 2. Application Server Configuration
This application requires specific JNDI resources to be configured on the server:
1. **JDBC Connection Pool:** Create a pool pointing to your MySQL database.
2. **JDBC Resource:** Create a JNDI resource named `jdbc/TechMartDS` mapping to the pool.
3. **JMS Resources:**
   - Create a Queue named `jms/OrderProcessingQueue`.
   - Create a Topic named `jms/LowStockTopic`.

### 3. Build and Deploy
1. Clone the repository.
2. Build the project: `mvn clean package` (generates a `.war` file).
3. Deploy the WAR file to your Payara server.

## 🚀 Future Enhancements & Known Issues

- [ ] **Security:** Implement BCrypt or Argon2 password hashing.
- [ ] **Security:** Implement secure session management (session fixation protection, expiration).
- [ ] **Security:** Introduce role-based authorization for customer and admin operations.
- [ ] **Security:** Implement CSRF protection for state-changing requests.
- [ ] **Security:** Enforce HTTPS for deployment.
- [ ] **Security:** Add server-side input validation.
- [ ] **Infrastructure:** Add Docker configuration and a GitHub Actions CI/CD pipeline.
- [ ] **Architecture:** Implement idempotent message processing to prevent double stock deduction on JMS redelivery.
- [ ] **Architecture:** Implement a Dead Letter Queue (DLQ) strategy for handling failed JMS message processing.
- [ ] **Testing:** Expand unit test coverage for edge cases in the checkout flow.

## 👨‍💻 Author

**Himansu Nethsara Ranasinghe**
- 🎓 BSc (Hons) Software Engineering Undergraduate (JIAT / BCU)
- 🔗 [LinkedIn](https://www.linkedin.com/in/himansu-nethsara/)
- 🐙 [GitHub](https://github.com/HimansuNethsara)