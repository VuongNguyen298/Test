# Sample module and tests

This repository contains a tiny sample Python module and pytest tests. Below are the files you can add to the repository:

## sample_module.py
```python
# Simple sample module to demonstrate unit tests

from typing import Union

Number = Union[int, float]

def add(a: Number, b: Number) -> Number:
    """Return the sum of a and b."""
    return a + b

def multiply(a: Number, b: Number) -> Number:
    """Return the product of a and b."""
    return a * b

def divide(a: Number, b: Number) -> Number:
    """Divide a by b. Raises ValueError if b is zero."""
    if b == 0:
        raise ValueError("division by zero")
    return a / b
```

## tests/test_sample.py
```python
import pytest
from sample_module import add, multiply, divide

@pytest.mark.parametrize("a,b,expected", [
    (1, 2, 3),
    (0, 0, 0),
    (-1, 1, 0),
    (2.5, 0.5, 3.0),
])
def test_add(a, b, expected):
    assert add(a, b) == expected

@pytest.mark.parametrize("a,b,expected", [
    (2, 3, 6),
    (0, 5, 0),
    (-2, 4, -8),
    (1.5, 2, 3.0),
])
def test_multiply(a, b, expected):
    assert multiply(a, b) == expected

def test_divide_normal():
    assert divide(6, 3) == 2
    assert pytest.approx(divide(5, 2), rel=1e-9) == 2.5

def test_divide_by_zero():
    with pytest.raises(ValueError, match="division by zero"):
        divide(1, 0)
```

## .github/workflows/pytest.yml (optional)
```yaml
name: Python tests

on:
  push:
    branches:
      - '**'
  pull_request:
    branches:
      - '**'

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: [3.10, 3.11]
    steps:
      - uses: actions/checkout@v4
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: ${{ matrix.python-version }}
      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install pytest
      - name: Run tests
        run: |
          pytest -q
```

How you can create the initial commit now
- Quick via GitHub web UI:
  1. Open https://github.com/VuongNguyen298/Test
  2. Click "Add file" → "Create new file"
  3. Name the file README.md, paste the contents above, and commit to create the repository's default branch (main).

- Or from your machine (git):
  1. git clone https://github.com/VuongNguyen298/Test.git
  2. cd Test
  3. Create README.md with the contents above
  4. git add README.md
  5. git commit -m "Initial commit: add README with sample module and tests"
  6. git branch -M main
  7. git push -u origin main

Once you've created that initial commit/branch, tell me (or reply "done") and I'll push the add-test-code branch with sample_module.py, tests/test_sample.py, and the CI workflow, and open a pull request for you.
