# Northwind Data Modeling: OLTP to Star Schema in Power BI

An end-to-end dimensional modeling and ETL project transforming the classic **13-table Northwind transactional (OLTP) database** into an optimized **Star Schema** in Power BI using **Power Query** and **DAX**.

> **Data & File Notice:** Raw database files and working `.pbix` files are excluded from this repository to keep the repository lightweight and protect local source configurations. This repository documents the dimensional architecture, ETL transformations, and schema design through model views.

---

## Architecture Transformation

### 1. Source Relational Schema (OLTP)
The raw Northwind database consists of **13 normalized transactional tables** (`Orders`, `Order Details`, `Products`, `Categories`, `Suppliers`, `Customers`, `Employees`, `EmployeeTerritories`, `Territories`, `Region`, `Shippers`, `CustomerCustomerDemo`, `CustomerDemographics`, plus system metadata `sysdiagrams`), resulting in complex multi-hop snowflake chains and redundant joins for analytical reporting[cite: 7].

![Northwind OLTP Source Schema](images/northwind_oltp_schema.jpg)

---

### 2. Target Dimensional Model (Star Schema)
Redesigned the model around a central grain-aligned fact table surrounded by denormalized dimension tables, a bridge table for many-to-many employee-territory relationships, and a custom `dim_date` calendar table[cite: 5, 6]:

* **Fact Table:**
  * `fact_order`: Consolidated order header and line-item metrics (`order_id`, `Quantity`, `Discount`, `freight`) linked to foreign keys (`customer_id`, `employee_id`, `product_id`, `shipper_id`, `ship_location_key`, `order_date`, `required_date`)[cite: 5, 6].
* **Dimension & Bridge Tables:**
  * `dim_product`: Denormalized product attributes merging `Products`, `Categories`, and `Suppliers` (`product_name`, `category`, `supplier_name`, `unit`, `reorder_level`, `discontinued`)[cite: 5, 6, 7].
  * `dim_customer`: Cleaned customer master data (`customer_name`, `company_name`, `city`, `country`, `postal_code`)[cite: 5, 6].
  * `dim_employee` & `bridge_employee_territories` & `dim_territories`: Modeled employee hierarchy and resolved many-to-many territory assignments (`territory`, `region`) cleanly without snowflake bottlenecks[cite: 5, 6].
  * `dim_ship_location`: Extracted shipping destination attributes (`ship_address`, `ShipCity`, `ship_region`, `ship_postal_code`, `ship_country`) via a surrogate `ship_location_key` to keep the fact table lean[cite: 5, 6].
  * `dim_shipper`: Carrier details (`company_name`, `phone`)[cite: 5, 6].
  * `dim_date`: Custom calendar table supporting time-intelligence analysis (`Date`, `day_name`, `month_name`, `month_num`, `quarter`)[cite: 6].

![Northwind Star Schema Model](images/northwind_star_schema.jpg)

---

### 3. Power Query Organization & ETL Workflow
Structured queries into clean functional folders (`Facts`, `Dimensions`, and disabled-load staging `Other Queries`) to maintain clear data lineage and fast model refresh performance[cite: 5]:

* Removed unused system and empty demographic tables (`sysdiagrams`, `CustomerDemographics`, `CustomerCustomerDemo`)[cite: 5, 7].
* Flattened multi-level lookups (`Categories` & `Suppliers` into `dim_product`; `Region` into `dim_territories`)[cite: 5, 6, 7].
* Standardized column naming conventions (`snake_case`) and enforced strict data types across all keys and measures[cite: 5, 6].

![Power Query Query Groups](images/northwind_power_query_groups.jpg)

---

## Tools & Stack
- **Power BI Desktop & Power Query (M)** — ETL, Denormalization, Surrogate Keys & Query Staging
- **Dimensional Modeling** — Star Schema, Bridge Tables & Custom Date Dimension
- **Git & GitHub** — Version Control & Portfolio Documentation
