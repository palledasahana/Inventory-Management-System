# Inventory-Management-System
# 📦 Inventory Management System

A full-featured **command-line Inventory Management System** built with Python and SQLite. Designed for small businesses and warehouses to manage products, track stock movements, handle suppliers, and generate reports — all without any external dependencies.

---

## 🚀 Features

| Feature | Description |
|--------|-------------|
| 🔐 User Authentication | Login system with Admin and Staff roles |
| 📦 Product Management | Add, update, delete, and search products with SKU |
| 🏷️ Categories & Suppliers | Manage product categories and supplier information |
| 📥 Stock In / 📤 Stock Out | Record purchases and sales with transaction history |
| 🔧 Stock Adjustment | Manual stock correction with audit trail |
| ⚠️ Low Stock Alerts | Auto-detect products below reorder level |
| 📊 Analytics Dashboard | Summary stats, category-wise stock, and 30-day trends |
| 📁 CSV Export | Export inventory and transaction history to CSV files |

---

## 🗂️ Project Structure

```
inventory-management-system/
│
├── main.py                    # Entry point — CLI application
│
├── database/
│   └── db.py                  # SQLite connection, schema, seed data
│
├── models/
│   ├── product.py             # Product CRUD operations
│   ├── transaction.py         # Stock IN / OUT / ADJUSTMENT logic
│   └── category_supplier.py   # Category and Supplier management
│
├── reports/
│   └── report_generator.py    # Analytics queries + CSV export
│
├── tests/
│   └── test_inventory.py      # Unit tests (16 tests, all passing ✅)
│
├── requirements.txt
└── README.md
```

---

## 🛠️ Tech Stack

- **Language**: Python 3.8+
- **Database**: SQLite (via `sqlite3` standard library)
- **No external dependencies** — runs out of the box!

---

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/palledasahana/inventory-management-system.git
cd inventory-management-system
```

### 2. Run the application

```bash
python main.py
```

The SQLite database is automatically created on first run.

---

## 🔑 Default Login

| Username | Password | Role  |
|----------|----------|-------|
| admin    | admin123 | Admin |

> ⚠️ Change the default password after first login for security.

---

## 📋 Usage Guide

After logging in, use the numbered menu to navigate:

```
PRODUCTS
  1. View All Products
  2. Search Products
  3. Add Product
  4. Update Product
  5. Delete Product (Admin only)

STOCK
  6. Stock In  (Purchase/Receive)
  7. Stock Out (Issue/Sale)
  8. Stock Adjustment
  9. View Transaction History
 10. Low Stock Alerts

REPORTS
 11. Inventory Summary & Analytics
 12. Export Reports to CSV

SETTINGS
 13. Manage Categories
 14. Manage Suppliers
```

---

## 🧪 Running Tests

```bash
python tests/test_inventory.py
```

Expected output:
```
Ran 16 tests in 0.15s
OK
```

---

## 🗃️ Database Schema

```
users         → id, username, password, role
categories    → id, name, description
suppliers     → id, name, contact_person, phone, email, address
products      → id, name, sku, category_id, supplier_id, quantity,
                unit_price, cost_price, reorder_level, unit
transactions  → id, product_id, transaction_type (IN/OUT/ADJUSTMENT),
                quantity, unit_price, notes, created_at
```

---

## 📤 CSV Export

Reports are saved to the `reports/` folder with timestamps:
- `reports/inventory_YYYYMMDD_HHMMSS.csv`
- `reports/transactions_YYYYMMDD_HHMMSS.csv`

---

## 👩‍💻 Author

**Palleda Sahana**  
ECE Graduate, Class of 2024  
Ballari Institute of Technology and Management  

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
