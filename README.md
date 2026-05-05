 # 📦 Instagram Thrift Creator Store – ER Diagram

## 📌 Overview

This project represents the database design (ER Diagram) for a small Instagram-based thrift and handmade product store.

The business initially operates via Instagram DMs and WhatsApp, but as it grows, it requires a structured system to manage:

* Products (thrift & handmade)
* Inventory
* Customer orders
* Payments
* Shipping details

---

## 🧠 Business Understanding

This is not a typical e-commerce system.

* **Thrift Products**

  * Usually unique (only 1 piece available)
  * May have condition (used, like-new, etc.)

* **Handmade Products**

  * Can have multiple quantities
  * Produced in batches

The database design reflects this distinction using:

* `type` field in products
* `inventory` table with `quantity` and `is_unique`

---

## 🏗️ Entities

### 1. Customers

Stores customer details.

**Attributes:**

* customer_id (PK)
* name
* phone
* email
* address
* created_at
* updated_at

---

### 2. Products

Stores product information.

**Attributes:**

* product_id (PK)
* name
* description
* price
* category
* type (thrift / handmade)
* created_at
* updated_at

---

### 3. Product Variants

Handles size and color variations.

**Attributes:**

* variant_id (PK)
* product_id (FK)
* size
* color
* created_at
* updated_at

---

### 4. Inventory

Manages stock and condition.

**Attributes:**

* inventory_id (PK)
* product_id (FK)
* variant_id (FK)
* quantity
* condition
* is_unique
* created_at
* updated_at

---

### 5. Orders

Stores order details.

**Attributes:**

* order_id (PK)
* customer_id (FK)
* order_date
* total_amount
* status
* created_at
* updated_at

---

### 6. Order Items

Junction table for many-to-many relationship between orders and products.

**Attributes:**

* order_item_id (PK)
* order_id (FK)
* product_id (FK)
* variant_id (FK)
* quantity
* price_at_time
* created_at
* updated_at

---

### 7. Payments

Tracks payment details.

**Attributes:**

* payment_id (PK)
* order_id (FK)
* amount
* payment_method
* payment_status
* payment_date
* created_at
* updated_at

---

### 8. Shipping

Tracks delivery details.

**Attributes:**

* shipping_id (PK)
* order_id (FK)
* address
* courier_name
* tracking_number
* shipping_status
* created_at
* updated_at

---

## 🔗 Relationships

* One **Customer** can place many **Orders**
* One **Order** can have multiple **Order Items**
* One **Product** can appear in multiple **Order Items**
* One **Product** can have multiple **Variants**
* One **Product / Variant** maps to **Inventory**
* One **Order** has:

  * One **Payment**
  * One **Shipping record**

---

## 🔄 Cardinality Summary

| Relationship          | Type     |
| --------------------- | -------- |
| Customer → Orders     | 1 : Many |
| Order → Order Items   | 1 : Many |
| Product → Order Items | 1 : Many |
| Product → Variants    | 1 : Many |
| Order → Payment       | 1 : 1    |
| Order → Shipping      | 1 : 1    |

---

## 💡 Key Design Decisions

* Separated **Product** and **Inventory** for flexibility
* Used **OrderItems** as a junction table (many-to-many)
* Added **Variants** to support size and color
* Handled thrift vs handmade using:

  * `type`
  * `is_unique`
  * `quantity`
* Included **created_at** and **updated_at** for tracking

---

## 📊 Use Cases Supported

This design can answer:

* What products are available?
* Which items are thrift or handmade?
* How much stock is left?
* Which customer placed which order?
* What items are in an order?
* Is the order paid?
* Has the order been shipped or delivered?

---

## ✅ Conclusion

This ER diagram provides a scalable and normalized database structure tailored specifically for a growing thrift + handmade Instagram store.

It ensures:

* Clear separation of concerns
* Accurate inventory tracking
* Proper order management
* Extensibility for future growth

---
