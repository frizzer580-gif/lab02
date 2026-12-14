# Лабораторна робота 02: Створення складних SQL-запитів

- **Студент:** Березовий Арсеній
- **Група:** ІПЗ-31
- **Середовище:** Supabase (PostgreSQL)
- **База даних:** `technomart`
- **Обраний рівень складності:** Рівень 1

## 1. З'єднання таблиць (JOIN)

### 1.1. INNER JOIN (товари, категорії, постачальники)
```sql
SELECT p.product_name, c.category_name, s.company_name, p.unit_price
FROM products p
INNER JOIN categories c ON p.category_id = c.category_id
INNER JOIN suppliers s ON p.supplier_id = s.supplier_id
ORDER BY c.category_name, p.product_name;
```
![INNER JOIN](screenshots/01_inner_join_products.png)

### 1.2. LEFT JOIN (усі клієнти та кількість замовлень)
```sql
SELECT c.contact_name, c.company_name, r.region_name,
       COUNT(o.order_id) AS order_count
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
LEFT JOIN regions r ON c.region_id = r.region_id
GROUP BY c.customer_id, c.contact_name, c.company_name, r.region_name
ORDER BY order_count DESC, c.contact_name;
```
![LEFT JOIN](screenshots/02_left_join_customers.png)

### 1.3. Множинне з'єднання (6 таблиць)
```sql
SELECT o.order_id, o.order_date, cu.contact_name AS customer_name,
       p.product_name, c.category_name, s.company_name AS supplier_name,
       oi.quantity, oi.unit_price
FROM orders o
JOIN customers cu ON o.customer_id = cu.customer_id
JOIN order_items oi ON o.order_id = oi.order_id
JOIN products p ON oi.product_id = p.product_id
JOIN categories c ON p.category_id = c.category_id
JOIN suppliers s ON p.supplier_id = s.supplier_id
ORDER BY o.order_date DESC, o.order_id
LIMIT 30;
```
![Множинне з'єднання](screenshots/03_multi_join_orders.png)

## 2. Агрегатні функції, GROUP BY та HAVING

### 2.1. Статистика по категоріях
```sql
SELECT c.category_name,
       COUNT(p.product_id) AS product_count,
       AVG(p.unit_price) AS avg_price,
       MIN(p.unit_price) AS min_price,
       MAX(p.unit_price) AS max_price
FROM categories c
LEFT JOIN products p ON c.category_id = p.category_id
GROUP BY c.category_id, c.category_name
ORDER BY product_count DESC;
```
![Агрегація по категоріях](screenshots/04_agg_categories.png)

### 2.2. Продажі за регіонами
```sql
SELECT r.region_name,
       SUM(oi.quantity * oi.unit_price * (1 - COALESCE(oi.discount, 0))) AS total_sales,
       COUNT(DISTINCT o.order_id) AS orders_count
FROM regions r
JOIN customers cu ON r.region_id = cu.region_id
JOIN orders o ON cu.customer_id = o.customer_id
JOIN order_items oi ON o.order_id = oi.order_id
GROUP BY r.region_id, r.region_name
HAVING SUM(oi.quantity * oi.unit_price * (1 - COALESCE(oi.discount, 0))) > 0
ORDER BY total_sales DESC;
```
![Продажі за регіонами](screenshots/05_sales_by_region.png)

### 2.3. Постачальники з кількістю товарів > 2
```sql
SELECT s.supplier_id, s.company_name, COUNT(p.product_id) AS products_count
FROM suppliers s
JOIN products p ON s.supplier_id = p.supplier_id
GROUP BY s.supplier_id, s.company_name
HAVING COUNT(p.product_id) > 2
ORDER BY products_count DESC;
```
![Постачальники > 2](screenshots/06_suppliers_gt2.png)

## 3. Базові підзапити

### 3.1. Підзапит у WHERE
```sql
SELECT p.product_name, p.unit_price, c.category_name
FROM products p
INNER JOIN categories c ON p.category_id = c.category_id
WHERE p.unit_price > (
    SELECT AVG(p2.unit_price)
    FROM products p2
    WHERE p2.category_id = p.category_id
)
ORDER BY c.category_name, p.unit_price DESC;
```
![Підзапит у WHERE](screenshots/07_subquery_where_avg.png)

### 3.2. Підзапит з IN (замовлення 2024 року)
```sql
SELECT customer_id, contact_name, city
FROM customers
WHERE customer_id IN (
    SELECT DISTINCT customer_id
    FROM orders
    WHERE order_date >= '2024-01-01'
      AND order_date < '2025-01-01'
)
ORDER BY contact_name;
```
![Підзапит з IN](screenshots/08_subquery_in_2024.png)

### 3.3. Підзапит у SELECT та EXISTS
```sql
SELECT p.product_id, p.product_name, p.unit_price,
       (
           SELECT COALESCE(SUM(oi.quantity), 0)
           FROM order_items oi
           WHERE oi.product_id = p.product_id
       ) AS total_sold_qty
FROM products p
WHERE EXISTS (
    SELECT 1
    FROM order_items oi
    WHERE oi.product_id = p.product_id
)
ORDER BY total_sold_qty DESC;
```
![Підзапит у SELECT та EXISTS](screenshots/09_subquery_select_exists.png)

## 4. Висновки
Відпрацьовано `INNER JOIN`, `LEFT JOIN`, множинні з'єднання, агрегацію з `GROUP BY`/`HAVING` та підзапити (`WHERE`, `IN`, `SELECT`, `EXISTS`) на базі `technomart` у Supabase.