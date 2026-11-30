# campusbites-erd
Entity-Relationship Diagram (ERD) and database schema analysis for the CampusBites food delivery app
# CampusBites Food Delivery App — ERD

**Course:** DBMS and SQL Laboratory (Assignment 1)  
**Institution:** REVA Academy for Corporate Excellence, REVA University  
**Author:** Lohith SC  

## Overview
Entity-Relationship Diagram (ERD) and database design analysis for **CampusBites**, a campus food delivery application, modeled from 15 business rules using Chen notation.

## Files Included
* **`Lohith_SC_ERD.drawio`** — Editable draw.io diagram file.
* **`Lohith_SC_ERD.pdf`** — Complete assignment report (Business Rule Table, ERD, Validation Table, Constraints, and Reflection).

## Entities Covered
* **Strong Entities:** `Restaurant`, `Menu_Item`, `Customer`, `Address`, `Order`, `Rider`, `Rating`, `Payment`, `Promocode`
* **Weak Entity:** `Order_Item` (identified by `Order` via `contains`, partial key: `line_no`)

## How to Open the Diagram
1. Download `Lohith_SC_ERD.drawio`.
2. Open [app.diagrams.net](https://app.diagrams.net/) and load the file to view or edit.
