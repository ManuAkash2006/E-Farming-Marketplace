# 🌾 E-Farming Marketplace

![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.2-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)

## 📌 Project Overview

E-Farming Marketplace is a full-stack web application designed to connect farmers and customers through a digital agricultural marketplace.

The platform enables farmers to list agricultural products and customers to browse available products and manage their shopping carts.

The project aims to simplify agricultural trading and promote direct interaction between farmers and consumers.

## 🎯 Objectives

- Provide a digital marketplace for agricultural products.
- Enable direct interaction between farmers and customers.
- Simplify agricultural product discovery and purchasing.
- Provide user authentication and product management.
- Reduce dependency on traditional intermediaries.

## ✨ Key Features

- User registration and login
- Farmer product listings
- Agricultural product browsing
- Shopping cart management
- User management
- Frontend and backend API integration
- Database integration
- Spring Security-based authentication

## 🛠️ Technology Stack

| Category | Technologies |
|----------|-------------|
| Frontend | React.js, HTML, CSS, JavaScript |
| Backend | Java 17, Spring Boot |
| Database | MySQL |
| UI Framework | Bootstrap, React Bootstrap |
| Security | Spring Security |
| ORM | Spring Data JPA |
| API Communication | Axios |
| Build Tool | Maven |
| Routing | React Router |

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Farmers and Customers] --> B[React.js Frontend]
    B --> C[Spring Boot Backend]
    C --> D[Spring Security]
    C --> E[Spring Data JPA]
    E --> F[(MySQL Database)]
```

The frontend provides the user interface, while the Spring Boot backend handles application logic and database operations.

## 📂 Project Structure

```text
E-Farming-Marketplace/
│
├── e-farmer/
│   └── e_farmer/
│       ├── public/
│       ├── src/
│       │   ├── components/
│       │   ├── App.js
│       │   └── index.js
│       ├── package.json
│       └── package-lock.json
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   ├── resources/
│   │   └── webapp/
│   └── test/
│
├── pom.xml
├── .gitignore
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Java JDK 17
- Node.js and npm
- MySQL Server
- Apache Maven
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/ManuAkash2006/E-Farming-Marketplace.git
cd E-Farming-Marketplace
```

### 2. Configure the Database

Create a MySQL database:

```sql
CREATE DATABASE e_farmers;
```

Configure your local database connection in:

```text
src/main/resources/application.properties
```

Use your own local database credentials. Do not commit passwords or other sensitive information to GitHub.

### 3. Run the Backend

From the root project directory:

```bash
mvn spring-boot:run
```

### 4. Run the Frontend

Open a separate terminal:

```bash
cd e-farmer/e_farmer
npm install
npm start
```

The React development server typically runs at:

```text
http://localhost:3000
```

Additional local configuration may be required.

## 🔮 Future Enhancements

- Online payment integration
- Order tracking
- Product ratings and reviews
- Multilingual support
- Location-based product recommendations
- Farmer analytics dashboard

## 📚 Learning Outcomes

This project demonstrates practical concepts in:

- Full-stack web development
- REST API integration
- Database management
- User authentication
- Component-based frontend development
- Client-server architecture

## 👥 Project Credits

This application was developed collaboratively as an academic team project.

**Team Member:** Pulikonda Manu Akash

This repository showcases the collaborative project as part of my academic portfolio. Credit belongs to all original team members.
