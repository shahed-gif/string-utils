# string-utils

A small collection of Python string utility functions.

## Functions

- `reverse_string(s)` — Reverses a string
- `is_palindrome(s)` — Checks whether a string is a palindrome
- `count_vowels(s)` — Counts the number of vowels in a string

## Usage

```python
from string_utils import reverse_string, is_palindrome, count_vowels

reverse_string("hello")   # "olleh"
is_palindrome("racecar")  # True
count_vowels("hello")     # 2
```

## Running Tests

```bash
python -m pytest tests/
```
