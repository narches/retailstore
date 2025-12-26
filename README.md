
# Retail Store Inventory Management Backend IBM Project

## Overview

This project is a **Spring Boot** application designed to help retail store owners **manage inventory efficiently**. It provides RESTful APIs to perform CRUD operations on products, track stock levels, and manage categories from a secure backend interface.

The backend is intended to serve as the foundation for web or mobile applications for store management.

---

## Features

* **Product Management**: Add, update, delete, and view products.
* **Category Management**: Organize products into categories for easier inventory control.
* **Stock Tracking**: Monitor inventory levels and receive alerts for low stock.
* **Secure Access**: Admin authentication to ensure only authorized store owners manage inventory.
* **RESTful API Endpoints**: Easy integration with frontend apps.

---

## Technology Stack

* **Backend Framework**: Spring Boot
* **Database**: H2 / MySQL / PostgreSQL (configurable)
* **Security**: Spring Security (JWT-based authentication)
* **Build Tool**: Maven
* **Java Version**: 25+

---

1. **Build the project**

```bash
mvn clean install
```

4. **Run the application**

```bash
mvn spring-boot:run
```

5. **Access API**

* The backend runs on `http://localhost:8080`.
* Example endpoint: `GET /api/products` to list all products.

---

## API Endpoints

### Products

* `GET /api/products` – List all products
* `POST /api/products` – Add a new product
* `PUT /api/products/{id}` – Update product details
* `DELETE /api/products/{id}` – Delete a product

### Categories

* `GET /api/categories` – List all categories
* `POST /api/categories` – Add a new category
* `PUT /api/categories/{id}` – Update category
* `DELETE /api/categories/{id}` – Delete category

### Authentication

* `POST /api/auth/login` – Authenticate store owner
* `POST /api/auth/register` – Register new admin user

---