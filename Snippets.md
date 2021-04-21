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
