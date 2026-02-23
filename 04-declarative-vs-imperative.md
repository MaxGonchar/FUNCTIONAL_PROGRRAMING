# Declarative vs Imperative Programming

## Understanding the Paradigms

### Imperative Programming
**Imperative programming** focuses on **HOW** to do something. You write explicit instructions that tell the computer exactly what steps to take, in what order, and how to manipulate state.

Think of it like giving detailed driving directions:
- "Drive 2 blocks north"
- "Turn right at the traffic light"
- "Drive 3 more blocks"
- "Turn left"

### Declarative Programming
**Declarative programming** focuses on **WHAT** you want to achieve. You describe the desired result without specifying the step-by-step process to get there.

Think of it like telling someone your destination:
- "Take me to 123 Main Street"

The system figures out the "how" for you.

## Key Differences

| Aspect | Imperative | Declarative |
|--------|-----------|-------------|
| Focus | **How** to do it | **What** to achieve |
| Control Flow | Explicit loops, conditionals | Abstract operations |
| State | Mutable, changes over time | Immutable, transformations |
| Style | Step-by-step instructions | Describing desired outcome |
| Examples | for loops, while loops, if/else | map, filter, SQL, HTML |

## Basic Examples

### Example 1: Doubling Numbers

```python
numbers = [1, 2, 3, 4, 5]

# ❌ Imperative - HOW to double numbers
doubled_imperative = []
for num in numbers:
    doubled_imperative.append(num * 2)
print(doubled_imperative)  # [2, 4, 6, 8, 10]

# ✅ Declarative - WHAT we want (doubled numbers)
doubled_declarative = [num * 2 for num in numbers]
print(doubled_declarative)  # [2, 4, 6, 8, 10]

# ✅ Even more declarative
doubled_map = list(map(lambda x: x * 2, numbers))
print(doubled_map)  # [2, 4, 6, 8, 10]
```

### Example 2: Finding Even Numbers

```python
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

# ❌ Imperative - Step-by-step filtering
evens_imperative = []
for num in numbers:
    if num % 2 == 0:
        evens_imperative.append(num)
print(evens_imperative)  # [2, 4, 6, 8, 10]

# ✅ Declarative - Describe what we want
evens_declarative = [num for num in numbers if num % 2 == 0]
print(evens_declarative)  # [2, 4, 6, 8, 10]

# ✅ Using filter
evens_filter = list(filter(lambda x: x % 2 == 0, numbers))
print(evens_filter)  # [2, 4, 6, 8, 10]
```

### Example 3: Sum of Numbers

```python
numbers = [1, 2, 3, 4, 5]

# ❌ Imperative - Manually accumulating
total_imperative = 0
for num in numbers:
    total_imperative += num
print(total_imperative)  # 15

# ✅ Declarative - Express what we want
total_declarative = sum(numbers)
print(total_declarative)  # 15

# ✅ Using reduce (explicit accumulation, but more declarative)
from functools import reduce
total_reduce = reduce(lambda acc, x: acc + x, numbers, 0)
print(total_reduce)  # 15
```

## More Complex Examples

### Example 1: Data Transformation

```python
users = [
    {'name': 'Alice', 'age': 30, 'active': True},
    {'name': 'Bob', 'age': 25, 'active': False},
    {'name': 'Charlie', 'age': 35, 'active': True},
    {'name': 'Diana', 'age': 28, 'active': True},
]

# ❌ Imperative - Step-by-step processing
result_imperative = []
for user in users:
    if user['active']:
        if user['age'] >= 30:
            result_imperative.append(user['name'].upper())
print(result_imperative)  # ['ALICE', 'CHARLIE']

# ✅ Declarative - Express the transformation
result_declarative = [
    user['name'].upper() 
    for user in users 
    if user['active'] and user['age'] >= 30
]
print(result_declarative)  # ['ALICE', 'CHARLIE']

# ✅ Even more declarative with functions
active_and_senior = lambda u: u['active'] and u['age'] >= 30
get_name_upper = lambda u: u['name'].upper()

result_functional = list(map(get_name_upper, filter(active_and_senior, users)))
print(result_functional)  # ['ALICE', 'CHARLIE']
```

### Example 2: Grouping Data

```python
from itertools import groupby

products = [
    {'name': 'Apple', 'category': 'Fruit', 'price': 1.5},
    {'name': 'Banana', 'category': 'Fruit', 'price': 0.8},
    {'name': 'Carrot', 'category': 'Vegetable', 'price': 1.2},
    {'name': 'Broccoli', 'category': 'Vegetable', 'price': 2.0},
]

# ❌ Imperative - Manual grouping
grouped_imperative = {}
for product in products:
    category = product['category']
    if category not in grouped_imperative:
        grouped_imperative[category] = []
    grouped_imperative[category].append(product)

print(grouped_imperative)

# ✅ Declarative - Express grouping intent
from collections import defaultdict
grouped_declarative = defaultdict(list)
for product in products:
    grouped_declarative[product['category']].append(product)

print(dict(grouped_declarative))

# ✅ More declarative with groupby
sorted_products = sorted(products, key=lambda p: p['category'])
grouped_functional = {
    category: list(items)
    for category, items in groupby(sorted_products, key=lambda p: p['category'])
}
print(grouped_functional)
```

### Example 3: Nested Data Processing

```python
orders = [
    {'id': 1, 'items': [{'name': 'A', 'qty': 2, 'price': 10}, {'name': 'B', 'qty': 1, 'price': 20}]},
    {'id': 2, 'items': [{'name': 'C', 'qty': 3, 'price': 5}]},
    {'id': 3, 'items': [{'name': 'D', 'qty': 1, 'price': 50}, {'name': 'E', 'qty': 2, 'price': 15}]},
]

# ❌ Imperative - Calculate total for all orders
total_imperative = 0
for order in orders:
    for item in order['items']:
        total_imperative += item['qty'] * item['price']
print(f"Total: ${total_imperative}")  # Total: $155

# ✅ Declarative - Express what we're calculating
def order_total(order):
    return sum(item['qty'] * item['price'] for item in order['items'])

total_declarative = sum(order_total(order) for order in orders)
print(f"Total: ${total_declarative}")  # Total: $155

# ✅ Even more declarative
item_total = lambda item: item['qty'] * item['price']
order_total_v2 = lambda order: sum(map(item_total, order['items']))
total_functional = sum(map(order_total_v2, orders))
print(f"Total: ${total_functional}")  # Total: $155
```

## String Processing

### Example 1: Text Transformation

```python
text = "  hello world, this is python!  "

# ❌ Imperative - Step-by-step transformation
result_imperative = text
result_imperative = result_imperative.strip()
result_imperative = result_imperative.upper()
result_imperative = result_imperative.replace(',', '')
words = result_imperative.split()
result_imperative = ' '.join(words)
print(result_imperative)  # HELLO WORLD THIS IS PYTHON!

# ✅ Declarative - Chain of transformations
result_declarative = (
    text.strip()
        .upper()
        .replace(',', '')
)
print(' '.join(result_declarative.split()))  # HELLO WORLD THIS IS PYTHON!

# ✅ Using function composition
def pipe(*functions):
    def inner(value):
        for func in functions:
            value = func(value)
        return value
    return inner

transform = pipe(
    str.strip,
    str.upper,
    lambda s: s.replace(',', ''),
    str.split,
    lambda words: ' '.join(words)
)
result_functional = transform(text)
print(result_functional)  # HELLO WORLD THIS IS PYTHON!
```

### Example 2: Word Count

```python
text = "hello world hello python world hello"

# ❌ Imperative - Manual counting
word_count_imperative = {}
words = text.split()
for word in words:
    if word in word_count_imperative:
        word_count_imperative[word] += 1
    else:
        word_count_imperative[word] = 1
print(word_count_imperative)  # {'hello': 3, 'world': 2, 'python': 1}

# ✅ Declarative - Using Counter
from collections import Counter
word_count_declarative = Counter(text.split())
print(dict(word_count_declarative))  # {'hello': 3, 'world': 2, 'python': 1}

# ✅ Using reduce (more functional)
from functools import reduce

def count_word(counts, word):
    return {**counts, word: counts.get(word, 0) + 1}

word_count_functional = reduce(count_word, text.split(), {})
print(word_count_functional)  # {'hello': 3, 'world': 2, 'python': 1}
```

## Control Flow

### Example 1: Conditional Logic

```python
# ❌ Imperative - Explicit if/else chains
def get_grade_imperative(score):
    if score >= 90:
        return 'A'
    elif score >= 80:
        return 'B'
    elif score >= 70:
        return 'C'
    elif score >= 60:
        return 'D'
    else:
        return 'F'

print(get_grade_imperative(85))  # B

# ✅ Declarative - Lookup table
def get_grade_declarative(score):
    grades = [
        (90, 'A'),
        (80, 'B'),
        (70, 'C'),
        (60, 'D'),
        (0, 'F'),
    ]
    return next(grade for threshold, grade in grades if score >= threshold)

print(get_grade_declarative(85))  # B

# ✅ More declarative with dictionary
def get_grade_dict(score):
    for threshold, grade in [(90, 'A'), (80, 'B'), (70, 'C'), (60, 'D')]:
        if score >= threshold:
            return grade
    return 'F'

print(get_grade_dict(85))  # B
```

### Example 2: Error Handling

```python
# ❌ Imperative - Try/catch with state management
def process_data_imperative(items):
    results = []
    errors = []
    
    for item in items:
        try:
            result = 100 / item
            results.append(result)
        except ZeroDivisionError:
            errors.append(f"Cannot divide by zero: {item}")
        except Exception as e:
            errors.append(f"Error processing {item}: {e}")
    
    return results, errors

data = [10, 5, 0, 2, 'x', 1]
results, errors = process_data_imperative(data)
print(f"Results: {results}")
print(f"Errors: {errors}")

# ✅ Declarative - Separate processing from error handling
def safe_divide(item):
    try:
        return ('ok', 100 / item)
    except Exception as e:
        return ('error', str(e))

def process_data_declarative(items):
    processed = [safe_divide(item) for item in items]
    results = [value for status, value in processed if status == 'ok']
    errors = [value for status, value in processed if status == 'error']
    return results, errors

results, errors = process_data_declarative(data)
print(f"Results: {results}")
print(f"Errors: {errors}")
```

## Real-World Examples

### Example 1: Data Pipeline

```python
# Sample data
transactions = [
    {'id': 1, 'amount': 100, 'type': 'credit', 'category': 'salary'},
    {'id': 2, 'amount': 50, 'type': 'debit', 'category': 'groceries'},
    {'id': 3, 'amount': 200, 'type': 'credit', 'category': 'bonus'},
    {'id': 4, 'amount': 30, 'type': 'debit', 'category': 'transport'},
    {'id': 5, 'amount': 75, 'type': 'debit', 'category': 'groceries'},
]

# ❌ Imperative - Manual step-by-step processing
def analyze_imperative(transactions):
    # Filter credits
    credits = []
    for t in transactions:
        if t['type'] == 'credit':
            credits.append(t)
    
    # Extract amounts
    amounts = []
    for t in credits:
        amounts.append(t['amount'])
    
    # Calculate total
    total = 0
    for amount in amounts:
        total += amount
    
    return total

print(f"Total credits: ${analyze_imperative(transactions)}")  # $300

# ✅ Declarative - Express the transformation pipeline
def analyze_declarative(transactions):
    return sum(
        t['amount'] 
        for t in transactions 
        if t['type'] == 'credit'
    )

print(f"Total credits: ${analyze_declarative(transactions)}")  # $300

# ✅ More functional with separate functions
is_credit = lambda t: t['type'] == 'credit'
get_amount = lambda t: t['amount']

def analyze_functional(transactions):
    return sum(map(get_amount, filter(is_credit, transactions)))

print(f"Total credits: ${analyze_functional(transactions)}")  # $300
```

### Example 2: Report Generation

```python
sales_data = [
    {'product': 'A', 'quantity': 10, 'price': 50},
    {'product': 'B', 'quantity': 5, 'price': 100},
    {'product': 'A', 'quantity': 3, 'price': 50},
    {'product': 'C', 'quantity': 8, 'price': 30},
    {'product': 'B', 'quantity': 2, 'price': 100},
]

# ❌ Imperative - Manual aggregation
def generate_report_imperative(sales):
    # Group by product
    grouped = {}
    for sale in sales:
        product = sale['product']
        if product not in grouped:
            grouped[product] = {'quantity': 0, 'revenue': 0}
        grouped[product]['quantity'] += sale['quantity']
        grouped[product]['revenue'] += sale['quantity'] * sale['price']
    
    # Convert to list
    report = []
    for product, data in grouped.items():
        report.append({
            'product': product,
            'total_quantity': data['quantity'],
            'total_revenue': data['revenue']
        })
    
    # Sort by revenue
    report.sort(key=lambda x: x['total_revenue'], reverse=True)
    
    return report

print(generate_report_imperative(sales_data))

# ✅ Declarative - Express aggregation intent
from collections import defaultdict

def generate_report_declarative(sales):
    # Group and aggregate
    grouped = defaultdict(lambda: {'quantity': 0, 'revenue': 0})
    for sale in sales:
        product = sale['product']
        grouped[product]['quantity'] += sale['quantity']
        grouped[product]['revenue'] += sale['quantity'] * sale['price']
    
    # Transform to report format
    report = [
        {
            'product': product,
            'total_quantity': data['quantity'],
            'total_revenue': data['revenue']
        }
        for product, data in grouped.items()
    ]
    
    # Sort by revenue descending
    return sorted(report, key=lambda x: x['total_revenue'], reverse=True)

print(generate_report_declarative(sales_data))

# ✅ More functional approach
def generate_report_functional(sales):
    from itertools import groupby
    
    # Sort first (required for groupby)
    sorted_sales = sorted(sales, key=lambda s: s['product'])
    
    # Group and aggregate
    def aggregate_product(product_sales):
        sales_list = list(product_sales)
        product = sales_list[0]['product']
        total_qty = sum(s['quantity'] for s in sales_list)
        total_rev = sum(s['quantity'] * s['price'] for s in sales_list)
        return {
            'product': product,
            'total_quantity': total_qty,
            'total_revenue': total_rev
        }
    
    report = [
        aggregate_product(sales)
        for _, sales in groupby(sorted_sales, key=lambda s: s['product'])
    ]
    
    return sorted(report, key=lambda x: x['total_revenue'], reverse=True)

print(generate_report_functional(sales_data))
```

### Example 3: Validation System

```python
user_data = {
    'username': 'alice',
    'email': 'alice@example.com',
    'age': 25,
    'password': 'secret123'
}

# ❌ Imperative - Sequential validation with state
def validate_imperative(user):
    errors = []
    
    # Username validation
    if len(user.get('username', '')) < 3:
        errors.append("Username must be at least 3 characters")
    
    # Email validation
    email = user.get('email', '')
    if '@' not in email or '.' not in email:
        errors.append("Invalid email format")
    
    # Age validation
    age = user.get('age', 0)
    if age < 18:
        errors.append("Must be 18 or older")
    
    # Password validation
    password = user.get('password', '')
    if len(password) < 8:
        errors.append("Password must be at least 8 characters")
    
    return len(errors) == 0, errors

is_valid, errors = validate_imperative(user_data)
print(f"Valid: {is_valid}, Errors: {errors}")

# ✅ Declarative - Define validation rules
def validate_declarative(user):
    validations = [
        (lambda u: len(u.get('username', '')) >= 3, 
         "Username must be at least 3 characters"),
        (lambda u: '@' in u.get('email', '') and '.' in u.get('email', ''), 
         "Invalid email format"),
        (lambda u: u.get('age', 0) >= 18, 
         "Must be 18 or older"),
        (lambda u: len(u.get('password', '')) >= 8, 
         "Password must be at least 8 characters"),
    ]
    
    errors = [msg for validator, msg in validations if not validator(user)]
    return len(errors) == 0, errors

is_valid, errors = validate_declarative(user_data)
print(f"Valid: {is_valid}, Errors: {errors}")

# ✅ More functional with validator functions
def create_validator(predicate, message):
    return lambda data: None if predicate(data) else message

def validate_functional(user):
    validators = [
        create_validator(
            lambda u: len(u.get('username', '')) >= 3,
            "Username must be at least 3 characters"
        ),
        create_validator(
            lambda u: '@' in u.get('email', '') and '.' in u.get('email', ''),
            "Invalid email format"
        ),
        create_validator(
            lambda u: u.get('age', 0) >= 18,
            "Must be 18 or older"
        ),
        create_validator(
            lambda u: len(u.get('password', '')) >= 8,
            "Password must be at least 8 characters"
        ),
    ]
    
    errors = [error for error in (v(user) for v in validators) if error]
    return len(errors) == 0, errors

is_valid, errors = validate_functional(user_data)
print(f"Valid: {is_valid}, Errors: {errors}")
```

## Benefits of Declarative Style

### 1. **More Readable**
```python
# Clear intent - what are we doing?
active_users = [user for user in users if user['active']]

# vs unclear steps
active_users = []
for user in users:
    if user['active']:
        active_users.append(user)
```

### 2. **Less Error-Prone**
```python
# No index errors possible
doubled = [x * 2 for x in numbers]

# vs potential bugs
doubled = []
for i in range(len(numbers)):
    doubled.append(numbers[i] * 2)  # What if index is wrong?
```

### 3. **Easier to Maintain**
```python
# Easy to modify the transformation
result = [
    user['name'].upper()
    for user in users
    if user['age'] >= 18 and user['active']
]

# Want to add another condition? Just add it:
result = [
    user['name'].upper()
    for user in users
    if user['age'] >= 18 and user['active'] and user['verified']
]
```

### 4. **Better Composition**
```python
# Compose transformations
def pipeline(data):
    return (
        data
        .filter(is_active)
        .map(extract_name)
        .map(str.upper)
        .sort()
    )

# vs nested loops and conditions
```

### 5. **Easier to Test**
```python
# Test individual predicates
assert is_active({'active': True}) == True
assert is_adult({'age': 25}) == True

# vs testing complex imperative logic
```

## When to Use Each Style

### Use Imperative When:
- **Performance is critical** and you need fine-grained control
- **Complex state management** is unavoidable (e.g., game loops)
- **Early termination** is important (break out of loops)
- **Low-level operations** like file I/O, system calls

### Use Declarative When:
- **Data transformations** (filtering, mapping, aggregating)
- **Business logic** that describes rules and policies
- **Code readability** is a priority
- **Testing** and maintenance are important
- **Parallel execution** might be beneficial

## Mixing Both Styles

Python allows you to mix imperative and declarative styles effectively:

```python
def process_orders(orders):
    # Declarative filtering
    valid_orders = [
        order for order in orders 
        if order['status'] == 'confirmed' and order['total'] > 0
    ]
    
    # Imperative processing when needed
    for order in valid_orders:
        # Complex stateful operation
        try:
            process_payment(order)
            update_inventory(order)
            send_confirmation(order)
        except PaymentError as e:
            handle_payment_failure(order, e)
    
    # Declarative aggregation
    total_revenue = sum(order['total'] for order in valid_orders)
    
    return total_revenue
```

## Practice Exercises

1. Refactor an imperative function that processes a list to use declarative style
2. Convert a nested loop structure to use list comprehensions
3. Rewrite a validation function from imperative to declarative
4. Create a data processing pipeline using only declarative operations
5. Compare performance between imperative and declarative approaches for a large dataset

## Key Takeaways

- **Imperative** = How to do it (step-by-step instructions)
- **Declarative** = What to achieve (describe the result)
- **Declarative code** is often more readable and maintainable
- **Python supports both** paradigms - use what fits best
- **List comprehensions**, `map()`, `filter()`, `reduce()` are declarative
- **For loops** with mutations are imperative
- **Functional programming** heavily favors declarative style
- **Mix both** styles pragmatically in real applications

---

**Previous Topic:** [3. First-Class and Higher-Order Functions](03-first-class-and-higher-order-functions.md)  
**Next Topic:** [5. Map, Filter, and Reduce](05-map-filter-reduce.md)
