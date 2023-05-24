# Snippets

## Aggregation

```python
OfficeStats(office:,
            total_comp? += compensation,
            average_comp? Avg= compensation,
            employee_count? += 1) distinct :-
  Employee(office:, compensation:);
```

## Inner Join

```python
EmployeeLocation(name:, city:) :-
  Employee(name:, office:),
  Office(office:, city:);
```

## FractionOfPurchasesByActiveCustomer
[FractionOfPurchasesByActiveCustomer](https://logica.dev/sandbox.html?program=%23+Problem%3A%0A%23+We+consider+customer+highly+active+if+they+bought+more+than+3+books.%0A%23+For+each+book+what+fraction+of+purchases+are+done+by+highly+active+customers%3F%0AHighlyActive%28customer_id%29+%3D+%28num_purchases+%3E+3%29+%3A-%0A++Customers%28customer_id%3A%29%2C%0A++num_purchases+%2B%3D+%28quantity+%3A-+Orders%28customer_id%3A%2C+quantity%3A%29%29%3B%0A%0AFractionOfPurchasesByActiveCustomer%28%0A++++book_name%29+Avg%3D+HighlyActive%28customer_id%29+%3A-%0A++Books%28book_id%3A%2C+book_name%3A%29%2C%0A++Orders%28book_id%3A%2C+quantity%3A%2C+customer_id%3A%29%3B&main_predicate=FractionOfPurchasesByActiveCustomer)
