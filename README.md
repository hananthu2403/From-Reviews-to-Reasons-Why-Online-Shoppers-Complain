# From Reviews to Reasons: Why Online Shoppers Complain

![Dashboard](dashboard.png)

## Business question
Why do customers leave 1-2 star reviews, and what should be fixed first?

## Key findings
- 14.7% of 99,224 reviews were 1-2 stars.
- 62.4% of late orders got 1-2 stars, against 9.3% of on-time orders.
- Orders with no recorded delivery date had a 77.7% bad review rate.
- In 100 randomly sampled bad reviews with comments, 38 were about orders
  not received and 28 about wrong or missing items.

## Recommendations
1. Check that orders are complete before dispatch.
2. Follow up on orders with no delivery confirmation.
3. Warn customers early about delays.

## Can AI automate the complaint sorting?
Not yet with the model I tested. A free zero-shot model agreed with my
labels on only 55 of 100 reviews, mostly missing wrong or missing item
complaints. The complaint chart therefore uses my own labels (refined
with AI feedback).

## Limitations
The complaint sample is small, and the findings show associations,
not proven causes.

## Tools
Python, pandas, Hugging Face, Power BI

## Data
Olist Brazilian E-Commerce Public Dataset (Kaggle)
