# Pure Functions

## What is a Pure Function?

A **pure function** is a function that, given the same input, will always return the same output and has no side effects. It's one of the foundational concepts in functional programming.

Think of a pure function like a mathematical function: `f(x) = x + 2` always gives you the same result for the same input. If you put in 5, you always get 7. No surprises, no hidden behavior.

## Two Core Rules

### 1. Deterministic Output
The function must always return the same result for the same arguments.

### 2. No Side Effects
The function must not modify anything outside its scope:
- No modifying global variables
- No modifying input arguments
- No I/O operations (reading/writing files, databases, network calls)
- No printing to console
- No changing external state

## Examples in Python

### ✅ Pure Functions

```python
# Example 1: Simple calculation
def add(a, b):
    return a + b

# Always returns the same result for the same inputs
print(add(2, 3))  # 5
print(add(2, 3))  # 5
print(add(2, 3))  # 5
```

```python
# Example 2: String manipulation
def greet(name):
    return f"Hello, {name}!"

# Deterministic - same input, same output
print(greet("Alice"))  # "Hello, Alice!"
print(greet("Alice"))  # "Hello, Alice!"
```

```python
# Example 3: Working with lists (without mutation)
def double_numbers(numbers):
    # Creates a new list instead of modifying the original
    return [num * 2 for num in numbers]

original = [1, 2, 3]
result = double_numbers(original)
print(result)    # [2, 4, 6]
print(original)  # [1, 2, 3] - unchanged!
```

```python
# Example 4: Filtering data
def get_adults(people):
    """Returns a new list with only people aged 18+"""
    return [person for person in people if person['age'] >= 18]

users = [
    {'name': 'Alice', 'age': 25},
    {'name': 'Bob', 'age': 17},
    {'name': 'Charlie', 'age': 30}
]

adults = get_adults(users)
# Returns new list, original unchanged
```

```python
# Example 5: Complex calculation
def calculate_price(base_price, tax_rate, discount):
    """Calculate final price with tax and discount"""
    discounted = base_price * (1 - discount)
    final = discounted * (1 + tax_rate)
    return round(final, 2)

# Always returns same result for same inputs
price = calculate_price(100, 0.2, 0.1)  # 108.0
```

### ❌ Impure Functions

```python
# Example 1: Modifying global state
counter = 0

def increment():
    global counter
    counter += 1  # Side effect: modifies global variable
    return counter

# Not deterministic - returns different values
print(increment())  # 1
print(increment())  # 2
print(increment())  # 3
```

```python
# Example 2: Modifying input arguments
def add_item_impure(items, item):
    items.append(item)  # Side effect: modifies the input list
    return items

my_list = [1, 2, 3]
add_item_impure(my_list, 4)
print(my_list)  # [1, 2, 3, 4] - original list was modified!
```

```python
# Example 3: Using external state
import datetime

def get_greeting():
    hour = datetime.datetime.now().hour  # Depends on external state (time)
    if hour < 12:
        return "Good morning!"
    elif hour < 18:
        return "Good afternoon!"
    else:
        return "Good evening!"

# Returns different values at different times
```

```python
# Example 4: I/O operations
def read_user_age():
    age = input("Enter your age: ")  # Side effect: I/O operation
    return int(age)

# Not deterministic - depends on user input
```

```python
# Example 5: Random behavior
import random

def roll_dice():
    return random.randint(1, 6)  # Not deterministic

# Returns different values each time
print(roll_dice())  # Maybe 3
print(roll_dice())  # Maybe 5
print(roll_dice())  # Maybe 1
```

## Converting Impure to Pure

### Example 1: Dependency Injection

**Impure:**
```python
import datetime

def is_business_hours():
    now = datetime.datetime.now()  # Hidden dependency
    return 9 <= now.hour < 17
```

**Pure:**
```python
def is_business_hours(current_time):
    """Pass time as parameter instead of reading it inside"""
    return 9 <= current_time.hour < 17

# Now testable and deterministic
from datetime import datetime
result = is_business_hours(datetime(2026, 1, 13, 14, 30))  # True
```

### Example 2: Avoiding Mutation

**Impure:**
```python
def update_user_age(user, new_age):
    user['age'] = new_age  # Modifies the input
    return user
```

**Pure:**
```python
def update_user_age(user, new_age):
    """Returns a new dictionary instead of modifying the input"""
    return {**user, 'age': new_age}

# Or using copy
def update_user_age_v2(user, new_age):
    updated = user.copy()
    updated['age'] = new_age
    return updated

original_user = {'name': 'Alice', 'age': 25}
updated_user = update_user_age(original_user, 26)

print(original_user)  # {'name': 'Alice', 'age': 25} - unchanged!
print(updated_user)   # {'name': 'Alice', 'age': 26}
```

### Example 3: Separating Calculation from I/O

**Impure:**
```python
def process_and_save(data):
    result = data * 2
    with open('output.txt', 'w') as f:
        f.write(str(result))
    return result
```

**Pure (Separation):**
```python
# Pure function - only does calculation
def process(data):
    return data * 2

# Impure function - only does I/O (kept separate)
def save_to_file(data, filename):
    with open(filename, 'w') as f:
        f.write(str(data))

# Usage
result = process(10)      # Pure - easy to test
save_to_file(result, 'output.txt')  # Impure - isolated
```

## Benefits of Pure Functions

### 1. **Testability**
Pure functions are incredibly easy to test - no setup, no mocks, no cleanup needed.

```python
def multiply(a, b):
    return a * b

# Testing is straightforward
assert multiply(2, 3) == 6
assert multiply(0, 5) == 0
assert multiply(-2, 4) == -8
```

### 2. **Predictability**
You always know what you're going to get. No hidden surprises.

```python
def calculate_discount(price, discount_percent):
    return price * (1 - discount_percent / 100)

# You can trust this function completely
final_price = calculate_discount(100, 20)  # Always 80.0
```

### 3. **Debugging**
When something goes wrong, pure functions are easy to debug. The problem is always in the inputs or the logic, never in external state.

### 4. **Caching/Memoization**
Since pure functions always return the same output for the same input, you can cache results.

```python
from functools import lru_cache

@lru_cache(maxsize=128)
def expensive_calculation(n):
    """This pure function can be safely cached"""
    # Imagine this is a slow operation
    return sum(i * i for i in range(n))

# First call - calculates
result1 = expensive_calculation(10000)

# Second call - returns cached result instantly
result2 = expensive_calculation(10000)
```

### 5. **Parallelization**
Pure functions can be safely run in parallel since they don't share state.

```python
from multiprocessing import Pool

def square(x):
    return x * x

# Safe to parallelize because square() is pure
with Pool(4) as p:
    results = p.map(square, [1, 2, 3, 4, 5])
    print(results)  # [1, 4, 9, 16, 25]
```

### 6. **Refactoring**
Pure functions can be moved, renamed, or refactored without worrying about breaking external dependencies.

## Real-World Example: Data Processing

```python
# Pure functions for data processing pipeline

def parse_user_data(raw_data):
    """Parse raw user data into structured format"""
    return {
        'name': raw_data['name'].strip().title(),
        'age': int(raw_data['age']),
        'email': raw_data['email'].lower()
    }

def validate_user(user):
    """Validate user data - returns tuple (is_valid, errors)"""
    errors = []
    
    if not user['name']:
        errors.append("Name is required")
    if user['age'] < 18:
        errors.append("Must be 18 or older")
    if '@' not in user['email']:
        errors.append("Invalid email")
    
    return (len(errors) == 0, errors)

def calculate_user_tier(user):
    """Calculate user tier based on age"""
    age = user['age']
    if age < 25:
        return 'junior'
    elif age < 40:
        return 'standard'
    else:
        return 'senior'

def enrich_user(user):
    """Add calculated fields to user"""
    return {
        **user,
        'tier': calculate_user_tier(user),
        'display_name': f"{user['name']} ({user['tier']})"
    }

# Using the pipeline
raw_input = {'name': '  alice  ', 'age': '30', 'email': 'ALICE@EXAMPLE.COM'}

# Each step is pure and testable
parsed = parse_user_data(raw_input)
is_valid, errors = validate_user(parsed)

if is_valid:
    enriched = enrich_user(parsed)
    print(enriched)
    # {
    #     'name': 'Alice',
    #     'age': 30,
    #     'email': 'alice@example.com',
    #     'tier': 'standard',
    #     'display_name': 'Alice (standard)'
    # }
```

## Common Pitfalls

### ❌ Mistake 1: Hidden Mutation
```python
def add_discount(product):
    product['price'] *= 0.9  # Mutates input!
    return product
```

### ✅ Fix: Return New Object
```python
def add_discount(product):
    return {**product, 'price': product['price'] * 0.9}
```

### ❌ Mistake 2: Default Mutable Arguments
```python
def add_to_list(item, lst=[]):  # Dangerous!
    lst.append(item)
    return lst

# This creates confusing behavior
print(add_to_list(1))  # [1]
print(add_to_list(2))  # [1, 2] - Wait, what?
```

### ✅ Fix: Use None as Default
```python
def add_to_list(item, lst=None):
    if lst is None:
        lst = []
    return lst + [item]  # Returns new list

print(add_to_list(1))  # [1]
print(add_to_list(2))  # [2] - Correct!
```

## When to Use Pure Functions

### ✅ Great for:
- Business logic and calculations
- Data transformations
- Validation and parsing
- Utility functions
- Testing-critical code

### ⚠️ Not suitable for:
- User interactions (input/output)
- Database operations
- File system operations
- Network requests
- Logging (though you can separate the logic from logging)

**Best Practice:** Write as much of your application as possible using pure functions, and isolate the impure parts (I/O, state changes) to the edges of your system.

## Practice Exercises

1. Write a pure function that calculates the total price of items in a shopping cart
2. Convert this impure function to pure:
   ```python
   total = 0
   def add_to_total(amount):
       global total
       total += amount
       return total
   ```
3. Create a pure function that filters a list of users by age range
4. Write a pure function that merges two dictionaries without modifying either

## Key Takeaways

- Pure functions are **predictable**: same input → same output
- Pure functions have **no side effects**: don't modify anything outside their scope
- Pure functions are **easy to test**: no setup or teardown needed
- Pure functions are **safe to cache**: results can be memoized
- Pure functions are **composable**: can be combined to build complex logic

---

**Next Topic:** [2. Immutability](02-immutability.md)
