# 📘 README – E-Commerce Relational Database
## 📦 Overview

This project implements a relational database schema for an E-commerce Store.
#### It captures:
- User accounts and addresses
- Products and inventory
- Orders, order items, and payments
- Customer reviews
The schema is normalized, ensures data integrity using constraints, and resolves many-to-many relationships with junction tables.

## 🛠️ Database Schema
### 1. Users
Stores customer and admin information.
```
  CREATE TABLE Users (
    user_id INT PRIMARY KEY AUTO_INCREMENT,
    full_name VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    phone VARCHAR(20) UNIQUE,
    role ENUM('customer', 'admin') DEFAULT 'customer',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 2. Addresses
A user can have multiple addresses (One-to-Many)
```
CREATE TABLE Addresses (
    address_id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    street VARCHAR(150) NOT NULL,
    city VARCHAR(100) NOT NULL,
    state VARCHAR(100),
    country VARCHAR(100) NOT NULL,
    postal_code VARCHAR(20),
    CONSTRAINT fk_addresses_users FOREIGN KEY (user_id) 
        REFERENCES Users(user_id)
        ON DELETE CASCADE
        ON UPDATE CASCADE
);
```

### 3. Products
Stores product details.
```
CREATE TABLE Products (
    product_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(150) NOT NULL,
    description TEXT,
    price DECIMAL(10,2) NOT NULL,
    sku VARCHAR(50) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 4. Inventory
Each product has exactly one inventory record (One-to-One).
```
CREATE TABLE Inventory (
    inventory_id INT PRIMARY KEY AUTO_INCREMENT,
    product_id INT NOT NULL UNIQUE,
    quantity INT NOT NULL DEFAULT 0,
    CONSTRAINT fk_inventory_products FOREIGN KEY (product_id) 
        REFERENCES Products(product_id)
        ON DELETE CASCADE
        ON UPDATE CASCADE
);
```

### 5. Orders
A user can place many orders (One-to-Many).
```
CREATE TABLE Orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    order_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status ENUM('pending', 'processing', 'shipped', 'delivered', 'cancelled') DEFAULT 'pending',
    total_amount DECIMAL(10,2) NOT NULL,
    CONSTRAINT fk_orders_users FOREIGN KEY (user_id) 
        REFERENCES Users(user_id)
        ON DELETE CASCADE
        ON UPDATE CASCADE
);
```

### 6. Order_Items
Resolves the many-to-many between Orders and Products.
```
CREATE TABLE Order_Items (
    order_item_id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL CHECK (quantity > 0),
    price DECIMAL(10,2) NOT NULL, -- price at purchase time
    CONSTRAINT fk_orderitems_orders FOREIGN KEY (order_id) 
        REFERENCES Orders(order_id)
        ON DELETE CASCADE
        ON UPDATE CASCADE,
    CONSTRAINT fk_orderitems_products FOREIGN KEY (product_id) 
        REFERENCES Products(product_id)
        ON DELETE CASCADE
        ON UPDATE CASCADE,
    UNIQUE (order_id, product_id)
);
```

### 7. Payments
Each order has one payment (One-to-One).
```
CREATE TABLE Payments (
    payment_id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT NOT NULL UNIQUE,
    amount DECIMAL(10,2) NOT NULL,
    method ENUM('credit_card', 'debit_card', 'paypal', 'bank_transfer', 'cash_on_delivery') NOT NULL,
    status ENUM('pending', 'completed', 'failed', 'refunded') DEFAULT 'pending',
    payment_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_payments_orders FOREIGN KEY (order_id) 
        REFERENCES Orders(order_id)
        ON DELETE CASCADE
        ON UPDATE CASCADE
);
```

### 8. Reviews
A user can review multiple products, but only once per product.
```
CREATE TABLE Reviews (
    review_id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    product_id INT NOT NULL,
    rating INT CHECK (rating BETWEEN 1 AND 5),
    comment TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_reviews_users FOREIGN KEY (user_id) 
        REFERENCES Users(user_id)
        ON DELETE CASCADE
        ON UPDATE CASCADE,
    CONSTRAINT fk_reviews_products FOREIGN KEY (product_id) 
        REFERENCES Products(product_id)
        ON DELETE CASCADE
        ON UPDATE CASCADE,
    UNIQUE (user_id, product_id)
);
```

## 🔗 Relationships Summary
✅ Users → Addresses: One-to-Many
✅ Users → Orders: One-to-Many
✅ Products → Inventory: One-to-One
✅ Orders ↔ Products (via Order_Items): Many-to-Many
✅ Orders → Payments: One-to-One
✅ Users → Reviews: One-to-Many
✅ Products → Reviews: One-to-Many

## 💻 Example Queries
### 1. Insert a new Order
```
INSERT INTO Orders (user_id, total_amount, status)
VALUES (1, 200.00, 'pending');
```

### 2. Insert Products into an Order
```
INSERT INTO Order_Items (order_id, product_id, quantity, price)
VALUES 
(1, 2, 3, 50.00),  -- 3 units of Product 2 at $50
(1, 5, 1, 50.00);  -- 1 unit of Product 5 at $50

```

## ✅ Features of This Design
- Data Integrity: Enforced using PRIMARY KEY, FOREIGN KEY, CHECK, and UNIQUE.
- Scalable: Supports multiple users, products, orders, and reviews.
- Normalized: Avoids redundancy by splitting data into logical tables.
- Flexible: Can be extended with features like discounts, categories, shipping info, etc.





