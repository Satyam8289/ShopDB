EcomSQL

EcomSQL is a fully-functional e-commerce database project designed for real-world scenarios, demonstrating advanced SQL skills including table design, constraints, triggers, stored procedures, and audit logging. This project simulates the backend of an e-commerce platform with customers, products, orders, payments, shipments, reviews, and promotions.

Features
✅ Core Tables

CUSTOMERS – Stores customer info with data validation and status management (ACTIVE/INACTIVE).

PRODUCTS – Stores product info with categories, stock, price, and active/inactive status.

ORDERS & ORDER_ITEMS – Handles orders, order items, and auto-calculation of total amount.

PAYMENTS – Manages payment details with validation for fraud and late payments.

SHIPMENTS – Tracks shipments with delivery dates and courier info.

PRODUCT_REVIEWS – Allows customers to review products with rating checks.

PROMOTIONS & PRODUCT_PROMOTIONS – Manages discounts and product-promotion mapping.

✅ Advanced SQL Features

Data Validation – Enforced via CHECK constraints and INSTEAD OF INSERT/UPDATE triggers.

Triggers for Automation

Stock deduction on new orders

Stock addition on order cancellation

Prevent invalid updates/inserts

Audit Logs – Separate log tables track changes in CUSTOMERS, PRODUCTS, ORDERS, PAYMENTS, SHIPMENTS, ORDER_ITEMS.

Stored Procedures – Example: CUSTOMER_FULL_DATA fetches complete transactional data for a customer.

✅ Real-world Constraints

Emails and phone numbers validated (@, .com, +91, numeric check).

Stock quantity and product price validation.

Payment consistency with orders.

Shipment date cannot be before order date.

Prevent deletion of delivered orders (soft delete implemented for customers/products).

Project Structure

Tables – Core business entities with proper PRIMARY KEY and FOREIGN KEY constraints.

Triggers – For enforcing business rules and automation.

Stored Procedures – For complex data retrieval and reporting.

Log Tables – Audit trail for all CRUD operations.

Example Queries
-- Get full data for a customer including orders, items, payments, shipments
EXEC CUSTOMER_FULL_DATA @CUSTOMER_ID = 1;

-- Check all active products
SELECT * FROM PRODUCTS WHERE STATUS='ACTIVE';

-- Track stock levels after orders
SELECT PRODUCT_NAME, STOCK_QTY FROM PRODUCTS;

Tech Stack

Database: MS SQL Server (SSMS)

SQL Concepts Used:

CHECK constraints, FOREIGN KEY, PRIMARY KEY

INSTEAD OF & AFTER triggers

Stored Procedures

Calculated Columns (e.g., SUBTOTAL)

Audit Logging

Use Case

This project is perfect for SQL developers or data analysts who want to showcase MNC-ready real-world database skills:

Enforcing data integrity

Automating business rules

Performing auditing & logging

Retrieving complex relational data

Future Enhancements

Integration with Power BI dashboards for visualization.

Adding user authentication & roles.

Advanced reporting and analytics procedures.

Author

Satyam Kumar Jha – Aspiring SQL Developer | Real-world SQL Projects | Data Analytics Enthusiast