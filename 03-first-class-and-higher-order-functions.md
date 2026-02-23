# First-Class and Higher-Order Functions

## What are First-Class Functions?

In Python, functions are **first-class citizens**. This means functions are treated just like any other value - they can be:

- Assigned to variables
- Passed as arguments to other functions
- Returned from other functions
- Stored in data structures (lists, dictionaries, etc.)

This is a powerful concept that enables functional programming patterns in Python.

## Functions as Values

### Assigning Functions to Variables

```python
# Functions can be assigned to variables
def greet(name):
    return f"Hello, {name}!"

# Assign function to a variable
say_hello = greet

# Both work the same way
print(greet("Alice"))      # Hello, Alice!
print(say_hello("Bob"))    # Hello, Bob!
```

```python
# Multiple references to the same function
def add(a, b):
    return a + b

addition = add
sum_numbers = add
plus = add

print(addition(2, 3))      # 5
print(sum_numbers(4, 5))   # 9
print(plus(10, 20))        # 30
```

### Storing Functions in Data Structures

```python
# Functions in a list
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

def multiply(a, b):
    return a * b

def divide(a, b):
    return a / b if b != 0 else None

# Store in a list
operations = [add, subtract, multiply, divide]

# Use them
for op in operations:
    print(op(10, 2))
# 12
# 8
# 20
# 5.0
```

```python
# Functions in a dictionary (dispatch table)
def create_calculator():
    return {
        '+': lambda a, b: a + b,
        '-': lambda a, b: a - b,
        '*': lambda a, b: a * b,
        '/': lambda a, b: a / b if b != 0 else None,
        '**': lambda a, b: a ** b,
    }

calc = create_calculator()
print(calc['+'](5, 3))    # 8
print(calc['**'](2, 10))  # 1024
```

```python
# Real-world example: Command handlers
def handle_create(data):
    return f"Creating: {data}"

def handle_update(data):
    return f"Updating: {data}"

def handle_delete(data):
    return f"Deleting: {data}"

# Dispatch table
handlers = {
    'CREATE': handle_create,
    'UPDATE': handle_update,
    'DELETE': handle_delete,
}

# Process commands
command = 'UPDATE'
data = {'id': 123, 'name': 'New Name'}
result = handlers[command](data)
print(result)  # Updating: {'id': 123, 'name': 'New Name'}
```

## Higher-Order Functions

A **higher-order function** is a function that either:
1. Takes one or more functions as arguments, OR
2. Returns a function as its result

### Functions as Arguments

```python
# Example 1: Basic higher-order function
def apply_operation(x, y, operation):
    """Apply an operation function to two numbers"""
    return operation(x, y)

def add(a, b):
    return a + b

def multiply(a, b):
    return a * b

# Pass functions as arguments
print(apply_operation(5, 3, add))       # 8
print(apply_operation(5, 3, multiply))  # 15
print(apply_operation(5, 3, lambda a, b: a ** b))  # 125
```

```python
# Example 2: Processing with different strategies
def process_numbers(numbers, transformer):
    """Transform each number using the provided function"""
    return [transformer(n) for n in numbers]

def square(x):
    return x ** 2

def double(x):
    return x * 2

def negate(x):
    return -x

nums = [1, 2, 3, 4, 5]
print(process_numbers(nums, square))   # [1, 4, 9, 16, 25]
print(process_numbers(nums, double))   # [2, 4, 6, 8, 10]
print(process_numbers(nums, negate))   # [-1, -2, -3, -4, -5]
```

```python
# Example 3: Custom filtering
def filter_items(items, predicate):
    """Filter items using a predicate function"""
    return [item for item in items if predicate(item)]

numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

# Different predicates
is_even = lambda x: x % 2 == 0
is_greater_than_5 = lambda x: x > 5
is_prime = lambda x: x > 1 and all(x % i != 0 for i in range(2, int(x**0.5) + 1))

print(filter_items(numbers, is_even))           # [2, 4, 6, 8, 10]
print(filter_items(numbers, is_greater_than_5)) # [6, 7, 8, 9, 10]
print(filter_items(numbers, is_prime))          # [2, 3, 5, 7]
```

```python
# Example 4: Sorting with custom comparators
users = [
    {'name': 'Alice', 'age': 30, 'score': 85},
    {'name': 'Bob', 'age': 25, 'score': 92},
    {'name': 'Charlie', 'age': 35, 'score': 78},
]

# Sort by different criteria
by_age = lambda user: user['age']
by_score = lambda user: user['score']
by_name = lambda user: user['name']

print([u['name'] for u in sorted(users, key=by_age)])
# ['Bob', 'Alice', 'Charlie']

print([u['name'] for u in sorted(users, key=by_score, reverse=True)])
# ['Bob', 'Alice', 'Charlie']
```

### Functions Returning Functions

```python
# Example 1: Function factory
def create_multiplier(factor):
    """Returns a function that multiplies by factor"""
    def multiply(x):
        return x * factor
    return multiply

# Create specialized functions
double = create_multiplier(2)
triple = create_multiplier(3)
times_ten = create_multiplier(10)

print(double(5))      # 10
print(triple(5))      # 15
print(times_ten(5))   # 50
```

```python
# Example 2: Configurable validator
def create_range_validator(min_val, max_val):
    """Returns a validator function for a specific range"""
    def validate(value):
        return min_val <= value <= max_val
    return validate

# Create different validators
is_valid_age = create_range_validator(0, 120)
is_valid_percentage = create_range_validator(0, 100)
is_valid_temperature = create_range_validator(-273, 1000)

print(is_valid_age(25))           # True
print(is_valid_age(150))          # False
print(is_valid_percentage(95))    # True
print(is_valid_percentage(150))   # False
```

```python
# Example 3: Creating specialized formatters
def create_formatter(prefix, suffix):
    """Returns a function that formats strings with prefix/suffix"""
    def format_string(text):
        return f"{prefix}{text}{suffix}"
    return format_string

# Create different formatters
bold = create_formatter("**", "**")
italic = create_formatter("*", "*")
code = create_formatter("`", "`")
quote = create_formatter('"', '"')

print(bold("Hello"))      # **Hello**
print(italic("World"))    # *World*
print(code("print()"))    # `print()`
print(quote("text"))      # "text"
```

```python
# Example 4: Configuration-based function builder
def create_greeter(language):
    """Returns a greeting function for the specified language"""
    greetings = {
        'english': lambda name: f"Hello, {name}!",
        'spanish': lambda name: f"¡Hola, {name}!",
        'french': lambda name: f"Bonjour, {name}!",
        'german': lambda name: f"Guten Tag, {name}!",
    }
    return greetings.get(language, lambda name: f"Hi, {name}!")

greet_english = create_greeter('english')
greet_spanish = create_greeter('spanish')
greet_french = create_greeter('french')

print(greet_english("Alice"))  # Hello, Alice!
print(greet_spanish("Bob"))    # ¡Hola, Bob!
print(greet_french("Charlie")) # Bonjour, Charlie!
```

## Built-in Higher-Order Functions

Python provides several built-in higher-order functions:

### map()

```python
# Transform each element
numbers = [1, 2, 3, 4, 5]

# Double each number
doubled = list(map(lambda x: x * 2, numbers))
print(doubled)  # [2, 4, 6, 8, 10]

# Convert to strings
strings = list(map(str, numbers))
print(strings)  # ['1', '2', '3', '4', '5']

# Multiple iterables
a = [1, 2, 3]
b = [10, 20, 30]
sums = list(map(lambda x, y: x + y, a, b))
print(sums)  # [11, 22, 33]
```

### filter()

```python
# Keep only elements that match predicate
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

# Keep even numbers
evens = list(filter(lambda x: x % 2 == 0, numbers))
print(evens)  # [2, 4, 6, 8, 10]

# Keep numbers greater than 5
greater = list(filter(lambda x: x > 5, numbers))
print(greater)  # [6, 7, 8, 9, 10]
```

### sorted() with key

```python
# Sort with custom key function
words = ['apple', 'pie', 'zoo', 'a', 'be']

# By length
by_length = sorted(words, key=len)
print(by_length)  # ['a', 'be', 'pie', 'zoo', 'apple']

# By last character
by_last = sorted(words, key=lambda w: w[-1])
print(by_last)  # ['apple', 'a', 'be', 'pie', 'zoo']
```

## Function Composition

Combining simple functions to create more complex ones:

```python
# Example 1: Manual composition
def add_one(x):
    return x + 1

def double(x):
    return x * 2

def square(x):
    return x ** 2

# Compose manually
result = square(double(add_one(3)))  # ((3 + 1) * 2)^2 = 64
print(result)
```

```python
# Example 2: Composition helper
def compose(*functions):
    """Compose functions from right to left"""
    def composed(x):
        result = x
        for func in reversed(functions):
            result = func(result)
        return result
    return composed

# Create composed function
transform = compose(square, double, add_one)
print(transform(3))  # 64

# Another composition
process = compose(
    lambda x: x.upper(),
    lambda x: x.strip(),
    lambda x: x.replace(',', '')
)
print(process("  hello, world  "))  # HELLO WORLD
```

```python
# Example 3: Pipe (left to right composition)
def pipe(*functions):
    """Compose functions from left to right"""
    def piped(x):
        result = x
        for func in functions:
            result = func(result)
        return result
    return piped

# More intuitive reading order
process = pipe(
    lambda x: x.strip(),
    lambda x: x.replace(',', ''),
    lambda x: x.upper()
)
print(process("  hello, world  "))  # HELLO WORLD
```

```python
# Example 4: Data processing pipeline
def parse_number(text):
    """Extract number from text"""
    return float(''.join(c for c in text if c.isdigit() or c == '.'))

def apply_tax(amount):
    """Add 10% tax"""
    return amount * 1.10

def round_to_cents(amount):
    """Round to 2 decimal places"""
    return round(amount, 2)

def format_currency(amount):
    """Format as currency"""
    return f"${amount:.2f}"

# Compose the pipeline
calculate_total = pipe(
    parse_number,
    apply_tax,
    round_to_cents,
    format_currency
)

print(calculate_total("Price: $99.99"))  # $109.99
```

## Decorators as Higher-Order Functions

Decorators are a special type of higher-order function that wraps another function:

```python
# Example 1: Basic decorator
def uppercase_decorator(func):
    """Decorator that converts result to uppercase"""
    def wrapper(*args, **kwargs):
        result = func(*args, **kwargs)
        return result.upper()
    return wrapper

@uppercase_decorator
def greet(name):
    return f"hello, {name}"

print(greet("alice"))  # HELLO, ALICE
```

```python
# Example 2: Logging decorator
def log_calls(func):
    """Decorator that logs function calls"""
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__} with {args}, {kwargs}")
        result = func(*args, **kwargs)
        print(f"{func.__name__} returned {result}")
        return result
    return wrapper

@log_calls
def add(a, b):
    return a + b

result = add(3, 5)
# Calling add with (3, 5), {}
# add returned 8
```

```python
# Example 3: Timing decorator
import time

def timer(func):
    """Decorator that times function execution"""
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        end = time.time()
        print(f"{func.__name__} took {end - start:.4f} seconds")
        return result
    return wrapper

@timer
def slow_function():
    time.sleep(0.1)
    return "Done"

slow_function()
# slow_function took 0.1001 seconds
```

```python
# Example 4: Decorator with arguments
def repeat(times):
    """Decorator that repeats function execution"""
    def decorator(func):
        def wrapper(*args, **kwargs):
            results = []
            for _ in range(times):
                results.append(func(*args, **kwargs))
            return results
        return wrapper
    return decorator

@repeat(3)
def greet(name):
    return f"Hello, {name}!"

print(greet("Alice"))
# ['Hello, Alice!', 'Hello, Alice!', 'Hello, Alice!']
```

```python
# Example 5: Caching decorator (memoization)
def memoize(func):
    """Cache function results"""
    cache = {}
    def wrapper(*args):
        if args not in cache:
            cache[args] = func(*args)
        return cache[args]
    return wrapper

@memoize
def fibonacci(n):
    if n < 2:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)

print(fibonacci(10))  # Much faster with caching!
```

## Real-World Examples

### Example 1: Validation Pipeline

```python
def create_validator(*validation_funcs):
    """Create a validator that runs multiple validation functions"""
    def validate(value):
        errors = []
        for validator in validation_funcs:
            error = validator(value)
            if error:
                errors.append(error)
        return errors if errors else None
    return validate

# Individual validators
def min_length(length):
    def validator(value):
        return None if len(value) >= length else f"Must be at least {length} characters"
    return validator

def max_length(length):
    def validator(value):
        return None if len(value) <= length else f"Must be at most {length} characters"
    return validator

def contains_digit(value):
    return None if any(c.isdigit() for c in value) else "Must contain at least one digit"

def contains_uppercase(value):
    return None if any(c.isupper() for c in value) else "Must contain at least one uppercase letter"

# Create password validator
validate_password = create_validator(
    min_length(8),
    max_length(20),
    contains_digit,
    contains_uppercase
)

# Test
print(validate_password("abc"))  
# ['Must be at least 8 characters', 'Must contain at least one digit', 'Must contain at least one uppercase letter']

print(validate_password("Password123"))  
# None (valid)
```

### Example 2: Middleware Pattern

```python
def create_middleware_chain(*middlewares):
    """Create a chain of middleware functions"""
    def process(request):
        data = request
        for middleware in middlewares:
            data = middleware(data)
            if data is None:
                return None  # Stop processing
        return data
    return process

# Individual middleware
def authenticate(request):
    """Check authentication"""
    if request.get('token') == 'valid_token':
        return {**request, 'authenticated': True}
    return None

def log_request(request):
    """Log the request"""
    print(f"Request: {request.get('path')}")
    return request

def add_timestamp(request):
    """Add timestamp to request"""
    import datetime
    return {**request, 'timestamp': datetime.datetime.now()}

def validate_input(request):
    """Validate request data"""
    if 'path' in request:
        return request
    return None

# Create processing pipeline
process_request = create_middleware_chain(
    log_request,
    validate_input,
    authenticate,
    add_timestamp
)

# Test
request = {'path': '/api/data', 'token': 'valid_token'}
result = process_request(request)
print(result)
```

### Example 3: Strategy Pattern

```python
def create_pricing_calculator(strategy):
    """Create a price calculator with a specific strategy"""
    def calculate(base_price, quantity):
        return strategy(base_price, quantity)
    return calculate

# Different pricing strategies
def standard_pricing(base_price, quantity):
    return base_price * quantity

def bulk_discount_pricing(base_price, quantity):
    if quantity >= 100:
        return base_price * quantity * 0.9  # 10% discount
    elif quantity >= 50:
        return base_price * quantity * 0.95  # 5% discount
    return base_price * quantity

def tiered_pricing(base_price, quantity):
    if quantity <= 10:
        return base_price * quantity
    elif quantity <= 50:
        return (10 * base_price) + ((quantity - 10) * base_price * 0.95)
    else:
        return (10 * base_price) + (40 * base_price * 0.95) + ((quantity - 50) * base_price * 0.90)

# Create calculators with different strategies
standard_calc = create_pricing_calculator(standard_pricing)
bulk_calc = create_pricing_calculator(bulk_discount_pricing)
tiered_calc = create_pricing_calculator(tiered_pricing)

# Use them
print(standard_calc(10, 100))  # 1000
print(bulk_calc(10, 100))      # 900
print(tiered_calc(10, 100))    # 905
```

### Example 4: Event Handlers

```python
def create_event_system():
    """Create an event system using higher-order functions"""
    handlers = {}
    
    def on(event_name, handler):
        """Register an event handler"""
        if event_name not in handlers:
            handlers[event_name] = []
        handlers[event_name].append(handler)
    
    def emit(event_name, data):
        """Emit an event"""
        if event_name in handlers:
            for handler in handlers[event_name]:
                handler(data)
    
    def off(event_name, handler):
        """Remove an event handler"""
        if event_name in handlers:
            handlers[event_name].remove(handler)
    
    return on, emit, off

# Create event system
on, emit, off = create_event_system()

# Register handlers
def log_user_login(data):
    print(f"User logged in: {data['username']}")

def send_welcome_email(data):
    print(f"Sending welcome email to: {data['email']}")

def track_analytics(data):
    print(f"Tracking login event for: {data['username']}")

# Register multiple handlers for 'login' event
on('login', log_user_login)
on('login', send_welcome_email)
on('login', track_analytics)

# Emit event
emit('login', {'username': 'alice', 'email': 'alice@example.com'})
# User logged in: alice
# Sending welcome email to: alice@example.com
# Tracking login event for: alice
```

## Benefits of First-Class and Higher-Order Functions

### 1. **Code Reusability**
```python
# Generic sorting function
def sort_by(items, key_func):
    return sorted(items, key=key_func)

users = [{'name': 'Alice', 'age': 30}, {'name': 'Bob', 'age': 25}]

# Reuse with different key functions
by_name = sort_by(users, lambda u: u['name'])
by_age = sort_by(users, lambda u: u['age'])
```

### 2. **Abstraction**
```python
# Abstract away the iteration logic
def process_all(items, processor):
    return [processor(item) for item in items]

# Different processors
numbers = [1, 2, 3, 4, 5]
squared = process_all(numbers, lambda x: x ** 2)
stringified = process_all(numbers, str)
```

### 3. **Flexibility**
```python
# Change behavior at runtime
def create_api_client(base_url, auth_strategy):
    def make_request(endpoint):
        url = f"{base_url}{endpoint}"
        headers = auth_strategy()
        return f"Request to {url} with headers {headers}"
    return make_request

# Different auth strategies
def basic_auth():
    return {'Authorization': 'Basic xxx'}

def bearer_auth():
    return {'Authorization': 'Bearer token'}

client1 = create_api_client('https://api.example.com', basic_auth)
client2 = create_api_client('https://api.example.com', bearer_auth)
```

### 4. **Composition**
```python
# Build complex behavior from simple functions
def validate_email(email):
    return '@' in email

def validate_length(text):
    return 5 <= len(text) <= 50

def create_composite_validator(*validators):
    def validate(value):
        return all(v(value) for v in validators)
    return validate

email_validator = create_composite_validator(validate_email, validate_length)
```

## Common Patterns

### Callback Pattern
```python
def fetch_data(url, on_success, on_error):
    """Simulate async operation with callbacks"""
    try:
        # Simulate fetching
        data = {'status': 'ok', 'data': [1, 2, 3]}
        on_success(data)
    except Exception as e:
        on_error(e)

fetch_data(
    'https://api.example.com',
    on_success=lambda data: print(f"Success: {data}"),
    on_error=lambda e: print(f"Error: {e}")
)
```

### Partial Application
```python
from functools import partial

def power(base, exponent):
    return base ** exponent

# Create specialized functions
square = partial(power, exponent=2)
cube = partial(power, exponent=3)

print(square(5))  # 25
print(cube(5))    # 125
```

### Chaining
```python
class Chainable:
    def __init__(self, value):
        self.value = value
    
    def map(self, func):
        return Chainable(func(self.value))
    
    def filter(self, predicate):
        return Chainable(self.value if predicate(self.value) else None)
    
    def get(self):
        return self.value

result = (Chainable(5)
          .map(lambda x: x * 2)
          .map(lambda x: x + 1)
          .get())
print(result)  # 11
```

## Practice Exercises

1. Create a higher-order function that takes two functions and returns their composition
2. Implement a decorator that retries a function up to N times on failure
3. Build a function that returns a specialized filter based on configuration
4. Create a middleware system for processing HTTP requests
5. Implement a custom `map` function that works with multiple iterables

## Key Takeaways

- **First-class functions** can be assigned to variables, passed as arguments, and returned from functions
- **Higher-order functions** take functions as arguments or return functions
- Python's built-in higher-order functions: `map()`, `filter()`, `sorted()`, `reduce()`
- **Decorators** are higher-order functions that wrap other functions
- **Function composition** combines simple functions into complex ones
- Enables patterns like **callbacks**, **middleware**, **strategies**, and **pipelines**
- Creates more **flexible**, **reusable**, and **testable** code

---

**Previous Topic:** [2. Immutability](02-immutability.md)  
**Next Topic:** [4. Declarative vs Imperative Programming](04-declarative-vs-imperative.md)
