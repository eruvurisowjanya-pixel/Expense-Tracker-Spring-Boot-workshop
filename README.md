# Expense Tracker – REST API

A full-stack Expense Tracker application built using **Spring Boot, React.js, and MySQL** that allows users to create, view, update, delete, and manage their expenses through RESTful APIs.

## 🚀 Project Overview

The Expense Tracker application helps users record and manage their daily expenses by maintaining details such as expense title, description, amount, category, payment mode, date, merchant name, and location.

The backend is developed using Spring Boot REST APIs, while React.js provides the frontend interface. MySQL is used for persistent data storage.

## 🛠️ Technologies Used

### Backend
- Java
- Spring Boot
- Spring Web
- Spring Data JPA
- Hibernate
- MySQL
- Maven

### Frontend
- React.js
- JavaScript
- HTML
- CSS
- Axios / Fetch API

## ✨ Features

- Create a new expense
- Retrieve all expenses
- Retrieve an expense using its ID
- Retrieve expenses based on category
- Update existing expense details
- Delete an expense
- Store expense information in MySQL
- RESTful API integration with React frontend

## 📋 Expense Properties

| Property | Data Type | Description |
|---|---|---|
| expenseId | Long | Unique expense identifier |
| title | String | Expense title |
| description | String | Expense description |
| amount | BigDecimal | Expense amount |
| category | String | Expense category |
| paymentMode | String | Payment method |
| expenseDate | LocalDate | Date of expense |
| merchantName | String | Merchant or shop name |
| location | String | Expense location |

## 📁 Project Structure

```text
expense-tracker/
│
├── backend/
│   └── src/main/java/com/vcube/expensetracker/
│       ├── controller/
│       │   └── ExpenseController.java
│       ├── model/
│       │   └── ExpenseTracker.java
│       ├── service/
│       │   └── ExpenseTrackerService.java
│       └── repository/
│           └── ExpenseTrackerRepository.java
│
└── frontend/
    ├── src/
    │   ├── components/
    │   ├── pages/
    │   ├── services/
    │   ├── App.js
    │   └── index.js
    └── package.json
```

## 🔗 REST API Endpoints

Base URL:

```text
http://localhost:9998/expense
```

| Method | Endpoint | Description |
|---|---|---|
| POST | `/create` | Create a new expense |
| GET | `/getExpenses` | Retrieve all expenses |
| GET | `/getExpense/{expenseId}` | Retrieve expense by ID |
| GET | `/getExpense/cat/{category}` | Retrieve expenses by category |
| PUT | `/update/{expenseId}` | Update an existing expense |
| DELETE | `/del/{expenseId}` | Delete an expense |
| GET | `/hello` | Test API connectivity |

## 📦 Sample Request JSON

```json
{
  "title": "Entertainment Expense",
  "description": "Movie tickets and snacks",
  "amount": 850.00,
  "category": "Entertainment",
  "paymentMode": "UPI",
  "expenseDate": "2026-12-14",
  "merchantName": "PVR Cinemas",
  "location": "Vijayawada"
}
```

## ⚙️ Backend Configuration

Configure your MySQL database in `application.properties`.

```properties
spring.application.name=expensetracker

server.port=9998

spring.datasource.url=jdbc:mysql://localhost:3306/sowjanya
spring.datasource.username=root
spring.datasource.password=root
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

Make sure MySQL is running and the configured database exists.

## ▶️ How to Run the Project

### Backend – Spring Boot

1. Clone the repository.
2. Open the backend project in IntelliJ IDEA or Eclipse.
3. Configure MySQL credentials in `application.properties`.
4. Ensure the database is created.
5. Run the Spring Boot application.

Backend runs at:

```text
http://localhost:9998
```

### Frontend – React

1. Navigate to the frontend directory.
2. Install dependencies.
3. Start the React development server.

```bash
npm install
npm start
```

The React application will typically run at:

```text
http://localhost:3000
```

Configure the frontend API base URL to point to the Spring Boot backend.

## 🧪 API Testing

REST APIs can be tested using:

- Postman
- Thunder Client
- Browser for GET endpoints

For POST and PUT requests, provide JSON request bodies with `Content-Type: application/json`.

## 🔮 Future Enhancements

- User authentication and authorization
- Monthly and yearly expense reports
- Expense filtering by date range
- Dashboard with charts and statistics
- Budget management
- Export expense reports to PDF or Excel

## 👩‍💻 Author

Developed as a full-stack application using Spring Boot REST APIs and React.js.

---

**Expense Tracker – Track your expenses, manage your spending, and stay financially organized.**
