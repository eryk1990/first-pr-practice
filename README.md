# Calculator

A tiny Python calculator module.

## Functions

- `add(a, b)` - returns the sum of two numbers
- `subtract(a, b)` - returns the difference of two numbers
- `multiply(a, b)` - returns the product of two numbers
- `divide(a, b)` - returns the quotient of two numbers, raises `ValueError` on division by zero

## Usage

```python
from calculator import add

result = add(2, 3)
```

## Running tests

```bash
python -m unittest discover
```
