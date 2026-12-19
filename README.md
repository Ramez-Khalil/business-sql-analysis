# Order revenue and returns in SQL

Why do the product totals add up to $1,575 when completed orders earned $1,550? One customer returned a $25 wireless mouse. The product query counts every line item, while the completed-order query filters by order status.

## Results from the sample data

The four [reporting queries](schema/data/queries/business_questions.sql) were tested in SQLite 3.50.4 with foreign keys enabled. The sample has three customers, three products, three orders and four line items.

| Question | Result | Counting rule |
| --- | --- | --- |
| How much revenue came from completed orders? | $1,550 | Sum quantity times sale price for completed orders. |
| What was the gross value by product? | Laptop $1,200, office chair $300, wireless mouse $75 | Include all line items, including the return. |
| How many orders did each customer place? | One each | Count order IDs after a left join from customers. |
| What percentage of orders were returned? | 33.33% | Divide one returned order by three orders. |

## Reproduce the results

In a new SQLite database, enable foreign keys with `PRAGMA foreign_keys = ON;`. Execute the [schema](schema/create_tables.sql), [sample inserts](schema/data/insert_sample_data.sql) and [queries](schema/data/queries/business_questions.sql) in that order.

The data is fictional. For a larger dataset, group by customer and product IDs alongside names so that two people or products with the same name stay separate.
