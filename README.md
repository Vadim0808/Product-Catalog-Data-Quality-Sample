# Product Catalog Data Quality Review Sample

## Project Overview

This is a practice portfolio project demonstrating product catalog data quality review for an e-commerce store.

The goal of this project is to identify common product data issues such as missing fields, duplicate SKUs, inconsistent categories, unclear product titles, incorrect price formatting, and incomplete product descriptions.

This project shows how I review structured product data, detect errors, improve consistency, and prepare product information for better catalog quality.

## Target Role

This project is relevant for roles such as:

- AI Data Evaluator
- AI Data Annotator
- Data Quality Specialist
- Product Data Specialist
- Catalog Specialist
- E-commerce Operations Assistant
- Search Quality Rater

## Sample Product Catalog - Before Review

| SKU | Product Title | Category | Price | Color | Description | Status |
|---|---|---|---|---|---|---|
| BTL-001 | Water bottle | Kitchen | $15 | Blue | Stainless steel bottle | Needs Review |
| BTL-001 | Steel water bottle 24oz | Drinkware | 15.00 USD | Blue | Keeps drinks cold | Needs Review |
| BAG-202 | Travel backpack | Bags | $49.99 |  | Lightweight travel backpack with laptop pocket | Needs Review |
| DOG-15 | Dog leash strong | Pets | 18 | Black |  | Needs Review |
| MUG-88 | Ceramic Coffee Mug | Kitchenware | USD 12.99 | White | 12oz ceramic mug for hot drinks | Needs Review |
| SHOE-7 | Running shoes men | Clothing | $69.99 | Gray | Comfortable shoes | Needs Review |

## Issues Found

### 1. Duplicate SKU

The SKU `BTL-001` appears twice for similar water bottle products. Duplicate SKUs can create inventory confusion, order errors, and catalog management problems.

### 2. Inconsistent Category Names

Some categories are too broad or inconsistent:

- `Kitchen`
- `Kitchenware`
- `Drinkware`
- `Clothing`

For better catalog quality, categories should be standardized.

### 3. Missing Product Information

Some products have missing fields:

- Travel backpack is missing color.
- Dog leash is missing description.

Missing product information can reduce customer trust and make listings less useful.

### 4. Inconsistent Price Formatting

Prices use different formats:

- `$15`
- `15.00 USD`
- `18`
- `USD 12.99`

A consistent format should be used across the catalog.

### 5. Weak Product Titles

Some titles are too vague:

- `Water bottle`
- `Dog leash strong`
- `Running shoes men`

Clear product titles should include product type, key feature, size, or target customer when relevant.

## Corrected Product Catalog - After Review

| SKU | Product Title | Category | Price | Color | Description | Status |
|---|---|---|---|---|---|---|
| BTL-001 | Stainless Steel Water Bottle 24oz | Drinkware | $15.00 | Blue | Stainless steel 24oz water bottle designed to keep drinks cold. | Ready |
| BTL-002 | Insulated Steel Water Bottle 24oz | Drinkware | $15.00 | Blue | Insulated steel bottle for cold drinks, travel, gym, and daily use. | Ready |
| BAG-202 | Lightweight Travel Backpack with Laptop Pocket | Bags | $49.99 | Black | Lightweight travel backpack with laptop pocket and daily carry storage. | Ready |
| DOG-015 | Strong Black Dog Leash | Pet Supplies | $18.00 | Black | Durable black dog leash designed for everyday walks and secure handling. | Ready |
| MUG-088 | White Ceramic Coffee Mug 12oz | Drinkware | $12.99 | White | 12oz ceramic mug for coffee, tea, and other hot drinks. | Ready |
| SHOE-007 | Men's Gray Running Shoes | Footwear | $69.99 | Gray | Comfortable men's running shoes for training, walking, and daily use. | Ready |

## Data Quality Improvements Made

- Removed duplicate SKU issue by assigning a unique SKU.
- Standardized SKU formatting.
- Standardized price format.
- Improved unclear product titles.
- Added missing color information.
- Added missing product descriptions.
- Standardized product categories.
- Updated all product statuses from `Needs Review` to `Ready`.

## Final Notes

Clean and consistent product data improves customer experience, search quality, inventory accuracy, and e-commerce operations. This sample demonstrates attention to detail, structured review, error detection, and practical product catalog improvement.

## Skills Demonstrated

- Product data review
- Catalog quality control
- Error detection
- Data cleaning
- E-commerce product listing review
- SKU consistency
- Category standardization
- Structured data organization
- Written quality feedback
