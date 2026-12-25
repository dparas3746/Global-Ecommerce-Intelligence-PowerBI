# Source data dictionary

Source: supplied XLSX, Sheet1. All 62 headers were read directly. The declared range is A1:BJ1000124 (1,000,123 records plus header). Types below describe the first data row’s spreadsheet storage, not validated model data types; Excel dates are stored as serial numbers. Descriptions are interpretations of the field names, not a formal source schema.

| Column | Observed stored type | Description |
| --- | --- | --- |
| `order_id` | Text | Order identifier |
| `order_date` | Numeric (date serial) | Order date/time |
| `order_year` | Numeric | Order year |
| `order_month` | Numeric | Order month |
| `order_day` | Numeric | Day of month |
| `order_hour` | Numeric | Order hour |
| `order_minute` | Numeric | Order minute |
| `order_second` | Numeric | Order second |
| `is_weekend` | Text | Weekend indicator |
| `order_status` | Text | Order status |
| `return_reason` | Text | Reason for return |
| `customer_id` | Text | Customer identifier |
| `customer_name` | Text | Customer name; privacy review required |
| `gender` | Text | Gender |
| `age` | Numeric | Age |
| `customer_segment` | Text | Customer segment |
| `country` | Text | Customer country |
| `city` | Text | Customer city |
| `customer_loyalty_score` | Numeric | Customer loyalty score |
| `total_orders_by_customer` | Numeric | Customer's recorded total orders |
| `account_creation_date` | Numeric (date serial) | Account creation date |
| `product_id` | Text | Product identifier |
| `product_name` | Text | Product name |
| `category` | Text | Product category |
| `sub_category` | Text | Product subcategory |
| `brand` | Text | Product brand |
| `product_rating_avg` | Numeric | Average product rating |
| `product_reviews_count` | Numeric | Product review count |
| `stock_quantity` | Numeric | Stock quantity |
| `unit_price_usd` | Numeric | Unit price in USD |
| `quantity` | Numeric | Quantity |
| `discount_percent` | Numeric | Discount percentage |
| `discount_amount_usd` | Numeric | Discount amount in USD |
| `total_price_usd` | Numeric | Total price in USD |
| `cost_usd` | Numeric | Cost in USD |
| `profit_usd` | Numeric | Profit in USD |
| `tax_usd` | Numeric | Tax in USD |
| `currency` | Text | Currency |
| `payment_method` | Text | Payment method |
| `payment_status` | Text | Payment status |
| `installment_plan` | Text | Installment plan indicator |
| `shipping_method` | Text | Shipping method |
| `shipping_cost_usd` | Numeric | Shipping cost in USD |
| `delivery_days` | Numeric | Delivery duration in days |
| `shipping_country` | Text | Shipping destination country |
| `warehouse_location` | Text | Warehouse location |
| `delivery_status` | Text | Delivery status |
| `rating` | Numeric | Rating |
| `review_sentiment` | Text | Review sentiment |
| `customer_feedback` | Text | Customer feedback; privacy review required |
| `coupon_used` | Text | Coupon used indicator |
| `coupon_code` | Text | Coupon code |
| `campaign_source` | Text | Marketing campaign source |
| `device_type` | Text | Device type |
| `traffic_source` | Text | Traffic source |
| `session_duration_minutes` | Numeric | Session duration in minutes |
| `pages_visited` | Numeric | Pages visited |
| `abandoned_cart_before` | Text | Prior abandoned-cart indicator |
| `fraud_risk_score` | Numeric | Fraud risk score |
| `profit_margin_percent` | Numeric | Profit margin percentage |
| `order_priority` | Text | Order priority |
| `support_ticket_created` | Text | Support ticket created indicator |

## Data quality and provenance

Source generator, license, dates, null frequencies, duplicate counts, key uniqueness and exact field value ranges remain to be confirmed. The workbook contains identity-like data; do not export sample records or publish the raw file until the author confirms synthetic generation and rights.
