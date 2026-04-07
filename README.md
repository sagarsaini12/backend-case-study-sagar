# Backend Case Study - Inventory Management System

## Candidate: Sagar Saini

---

## 📌 Overview

This repository contains my solution for the Backend Engineering Intern Case Study. The task focuses on designing and implementing a scalable inventory management system for a B2B SaaS platform.

---

## 🔹 Part 1: Code Review & Debugging

### Issues Identified
- No input validation for required fields
- SKU uniqueness not enforced
- Multiple database commits causing inconsistency
- Product incorrectly linked to a single warehouse
- No transaction handling
- Price not handled as decimal
- Optional fields not handled safely
- No error handling

### Impact in Production
- API crashes if required fields are missing
- Duplicate SKUs create inconsistent data
- Partial data saved (product without inventory)
- Cannot support multi-warehouse system
- Pricing errors due to float precision

### Fixed Implementation

```python
from decimal import Decimal

@app.route('/api/products', methods=['POST'])
def create_product():
    data = request.json

    # Validate required fields
    if not data.get('name') or not data.get('sku') or not data.get('price'):
        return {"error": "Missing required fields"}, 400

    # Check SKU uniqueness
    if Product.query.filter_by(sku=data['sku']).first():
        return {"error": "SKU already exists"}, 400

    try:
        product = Product(
            name=data['name'],
            sku=data['sku'],
            price=Decimal(str(data['price']))
        )

        db.session.add(product)
        db.session.flush()

        # Optional inventory creation
        if data.get('warehouse_id'):
            inventory = Inventory(
                product_id=product.id,
                warehouse_id=data['warehouse_id'],
                quantity=data.get('initial_quantity', 0)
            )
            db.session.add(inventory)

        db.session.commit()

        return {
            "message": "Product created",
            "product_id": product.id
        }


Part 3 ----


@app.route('/api/companies/<int:company_id>/alerts/low-stock')
def low_stock_alerts(company_id):

    alerts = []

    products = Product.query.filter_by(company_id=company_id).all()

    for product in products:
        inventories = Inventory.query.filter_by(product_id=product.id).all()

        for inv in inventories:
            if inv.quantity < product.threshold:

                alert = {
                    "product_id": product.id,
                    "product_name": product.name,
                    "sku": product.sku,
                    "warehouse_id": inv.warehouse_id,
                    "warehouse_name": inv.warehouse.name,
                    "current_stock": inv.quantity,
                    "threshold": product.threshold,
                    "days_until_stockout": 10,  # assumed
                    "supplier": {
                        "id": product.suppliers[0].id if product.suppliers else None,
                        "name": product.suppliers[0].name if product.suppliers else None,
                        "contact_email": product.suppliers[0].contact_email if product.suppliers else None
                    }
                }

                alerts.append(alert)

    return {
        "alerts": alerts,
        "total_alerts": len(alerts)
    }

    except Exception:
        db.session.rollback()
        return {"error": "Internal server error"}, 500




 Part 2--
## 🔹 Part 2: Database Design

### 📊 Proposed Schema (SQL Style)

```sql
Companies(
    id PRIMARY KEY,
    name
);

Warehouses(
    id PRIMARY KEY,
    company_id FOREIGN KEY,
    name,
    location
);

Products(
    id PRIMARY KEY,
    company_id FOREIGN KEY,
    name,
    sku UNIQUE,
    price DECIMAL,
    product_type,
    threshold INT
);

Inventory(
    id PRIMARY KEY,
    product_id FOREIGN KEY,
    warehouse_id FOREIGN KEY,
    quantity INT
);

Inventory_Logs(
    id PRIMARY KEY,
    product_id,
    warehouse_id,
    change INT,
    created_at TIMESTAMP
);

Suppliers(
    id PRIMARY KEY,
    name,
    contact_email
);

Product_Suppliers(
    product_id,
    supplier_id
);

Bundles(
    bundle_id,
    product_id,
    quantity
);

