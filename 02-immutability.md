# Immutability

## What is Immutability?

**Immutability** means that once a data structure is created, it cannot be changed. Instead of modifying existing data, you create new data structures with the desired changes.

Think of it like this: when you write a number on paper, you don't erase and rewrite it - you write a new number on a new piece of paper. The original stays unchanged.

In functional programming, immutable data is the default way of working. This is a significant shift from traditional Python programming where we often modify lists, dictionaries, and objects in place.

## Mutable vs Immutable in Python

### Python's Built-in Immutable Types
```python
# These types are immutable by default
number = 42
text = "Hello"
frozen = frozenset([1, 2, 3])
point = (10, 20)  # tuple

# You can't change them - you create new ones
number = number + 1  # Creates new integer
text = text + " World"  # Creates new string
```

### Python's Built-in Mutable Types
```python
# These types are mutable - can be changed in place
my_list = [1, 2, 3]
my_dict = {'name': 'Alice'}
my_set = {1, 2, 3}

# These modify the original
my_list.append(4)
my_dict['age'] = 25
my_set.add(4)
```

## Why Immutability Matters

### Problem with Mutable Data

```python
# Example 1: Unexpected modifications
def process_data(items):
    items.append('processed')
    return items

my_data = [1, 2, 3]
result = process_data(my_data)

print(my_data)   # [1, 2, 3, 'processed'] - Oops! Modified!
print(result)    # [1, 2, 3, 'processed']
```

```python
# Example 2: Shared references
def create_user(name, settings):
    return {
        'name': name,
        'settings': settings
    }

default_settings = {'theme': 'light', 'notifications': True}

user1 = create_user('Alice', default_settings)
user2 = create_user('Bob', default_settings)

# Change user1's theme
user1['settings']['theme'] = 'dark'

print(user2['settings']['theme'])  # 'dark' - Wait, what?!
# Both users share the same settings object!
```

```python
# Example 3: Debugging nightmare
class Cart:
    def __init__(self):
        self.items = []
    
    def add_item(self, item):
        self.items.append(item)

cart = Cart()
cart.add_item('apple')

# Somewhere else in the code...
def process_cart(cart):
    cart.items.clear()  # Oops!
    # ... do something

process_cart(cart)
print(cart.items)  # [] - Where did my apple go?
```

## Working Immutably in Python

### Lists: Creating New Instead of Modifying

```python
# ❌ Mutable approach
def add_item_mutable(items, item):
    items.append(item)
    return items

# ✅ Immutable approach
def add_item_immutable(items, item):
    return items + [item]
    # or: return [*items, item]

original = [1, 2, 3]
new_list = add_item_immutable(original, 4)

print(original)  # [1, 2, 3] - unchanged
print(new_list)  # [1, 2, 3, 4]
```

```python
# More list operations - immutable style

def remove_item(items, item):
    """Remove item without modifying original"""
    return [x for x in items if x != item]

def update_at_index(items, index, new_value):
    """Update item at index without modifying original"""
    return items[:index] + [new_value] + items[index + 1:]

def filter_even(numbers):
    """Keep only even numbers"""
    return [n for n in numbers if n % 2 == 0]

# Usage
nums = [1, 2, 3, 4, 5]
print(remove_item(nums, 3))        # [1, 2, 4, 5]
print(update_at_index(nums, 2, 99)) # [1, 2, 99, 4, 5]
print(filter_even(nums))           # [2, 4]
print(nums)                        # [1, 2, 3, 4, 5] - still unchanged!
```

### Dictionaries: Creating New Copies

```python
# ❌ Mutable approach
def update_age_mutable(user, age):
    user['age'] = age
    return user

# ✅ Immutable approach - Method 1: dict unpacking
def update_age(user, age):
    return {**user, 'age': age}

# ✅ Immutable approach - Method 2: copy + update
def update_age_v2(user, age):
    updated = user.copy()
    updated['age'] = age
    return updated

user = {'name': 'Alice', 'age': 25}
updated = update_age(user, 26)

print(user)     # {'name': 'Alice', 'age': 25}
print(updated)  # {'name': 'Alice', 'age': 26}
```

```python
# Multiple updates
def update_user(user, **updates):
    """Update multiple fields immutably"""
    return {**user, **updates}

user = {'name': 'Alice', 'age': 25, 'city': 'NYC'}
updated = update_user(user, age=26, city='SF')

print(user)     # Original unchanged
print(updated)  # {'name': 'Alice', 'age': 26, 'city': 'SF'}
```

```python
# Removing keys
def remove_key(dictionary, key):
    """Remove a key without modifying original"""
    return {k: v for k, v in dictionary.items() if k != key}

user = {'name': 'Alice', 'age': 25, 'temp_token': 'xyz'}
cleaned = remove_key(user, 'temp_token')

print(cleaned)  # {'name': 'Alice', 'age': 25}
```

### Nested Structures: The Challenge

```python
# Problem: Shallow copy doesn't help with nested structures
user = {
    'name': 'Alice',
    'address': {
        'city': 'NYC',
        'zip': '10001'
    }
}

# ❌ This still mutates nested objects
updated = user.copy()
updated['address']['city'] = 'SF'  # Modifies original too!

print(user['address']['city'])  # 'SF' - Oops!
```

```python
# ✅ Solution 1: Manual deep copy
def update_city(user, new_city):
    return {
        **user,
        'address': {
            **user['address'],
            'city': new_city
        }
    }

user = {
    'name': 'Alice',
    'address': {'city': 'NYC', 'zip': '10001'}
}

updated = update_city(user, 'SF')
print(user['address']['city'])     # 'NYC' - unchanged!
print(updated['address']['city'])  # 'SF'
```

```python
# ✅ Solution 2: Using copy.deepcopy
from copy import deepcopy

def update_nested_field(data, path, value):
    """Update a nested field using path like ['address', 'city']"""
    result = deepcopy(data)
    current = result
    for key in path[:-1]:
        current = current[key]
    current[path[-1]] = value
    return result

user = {
    'name': 'Alice',
    'address': {'city': 'NYC', 'zip': '10001'}
}

updated = update_nested_field(user, ['address', 'city'], 'SF')
print(user['address']['city'])     # 'NYC'
print(updated['address']['city'])  # 'SF'
```

```python
# ✅ Solution 3: Helper function for deep updates
def deep_merge(original, updates):
    """Recursively merge updates into original (immutably)"""
    result = original.copy()
    for key, value in updates.items():
        if key in result and isinstance(result[key], dict) and isinstance(value, dict):
            result[key] = deep_merge(result[key], value)
        else:
            result[key] = value
    return result

user = {
    'name': 'Alice',
    'age': 25,
    'address': {'city': 'NYC', 'zip': '10001'},
    'preferences': {'theme': 'light'}
}

updated = deep_merge(user, {
    'age': 26,
    'address': {'city': 'SF'},  # Only city changes, zip preserved
    'preferences': {'notifications': True}
})

print(updated)
# {
#     'name': 'Alice',
#     'age': 26,
#     'address': {'city': 'SF', 'zip': '10001'},
#     'preferences': {'theme': 'light', 'notifications': True}
# }
```

## Immutable Data Classes

### Using dataclasses with frozen=True

```python
from dataclasses import dataclass

# ✅ Immutable data class
@dataclass(frozen=True)
class Point:
    x: int
    y: int
    
    def move(self, dx, dy):
        """Returns a new Point with updated coordinates"""
        return Point(self.x + dx, self.y + dy)
    
    def distance_from_origin(self):
        """Pure calculation - doesn't modify state"""
        return (self.x ** 2 + self.y ** 2) ** 0.5

p1 = Point(10, 20)
p2 = p1.move(5, -3)

print(p1)  # Point(x=10, y=20)
print(p2)  # Point(x=15, y=17)

# This will raise an error
# p1.x = 100  # FrozenInstanceError!
```

```python
@dataclass(frozen=True)
class User:
    name: str
    age: int
    email: str
    
    def with_age(self, new_age):
        """Return a new User with updated age"""
        return User(self.name, new_age, self.email)
    
    def with_email(self, new_email):
        """Return a new User with updated email"""
        return User(self.name, self.age, new_email)

user = User('Alice', 25, 'alice@example.com')
older_user = user.with_age(26)

print(user.age)       # 25
print(older_user.age) # 26
```

### Using namedtuple

```python
from collections import namedtuple

# Another way to create immutable structures
Person = namedtuple('Person', ['name', 'age', 'city'])

p1 = Person('Alice', 25, 'NYC')
# p1.age = 26  # AttributeError: can't set attribute

# To "update", use _replace()
p2 = p1._replace(age=26, city='SF')

print(p1)  # Person(name='Alice', age=25, city='NYC')
print(p2)  # Person(name='Alice', age=26, city='SF')
```

## Real-World Examples

### Example 1: Shopping Cart

```python
from dataclasses import dataclass
from typing import List

@dataclass(frozen=True)
class CartItem:
    product_id: str
    name: str
    price: float
    quantity: int
    
    def with_quantity(self, new_quantity):
        return CartItem(self.product_id, self.name, self.price, new_quantity)

@dataclass(frozen=True)
class ShoppingCart:
    items: tuple  # Use tuple instead of list for immutability
    
    def add_item(self, item):
        """Add item to cart, return new cart"""
        return ShoppingCart(self.items + (item,))
    
    def remove_item(self, product_id):
        """Remove item, return new cart"""
        new_items = tuple(item for item in self.items 
                         if item.product_id != product_id)
        return ShoppingCart(new_items)
    
    def update_quantity(self, product_id, quantity):
        """Update item quantity, return new cart"""
        new_items = tuple(
            item.with_quantity(quantity) if item.product_id == product_id else item
            for item in self.items
        )
        return ShoppingCart(new_items)
    
    def total_price(self):
        """Calculate total - pure function"""
        return sum(item.price * item.quantity for item in self.items)

# Usage
cart = ShoppingCart(())
cart = cart.add_item(CartItem('001', 'Apple', 1.50, 5))
cart = cart.add_item(CartItem('002', 'Banana', 0.75, 3))

print(f"Total: ${cart.total_price()}")  # Total: $9.75

cart = cart.update_quantity('001', 10)
print(f"Total: ${cart.total_price()}")  # Total: $17.25
```

### Example 2: Game State

```python
@dataclass(frozen=True)
class GameState:
    player_position: tuple
    score: int
    health: int
    items: tuple
    
    def move_player(self, dx, dy):
        """Return new state with updated position"""
        x, y = self.player_position
        return GameState(
            player_position=(x + dx, y + dy),
            score=self.score,
            health=self.health,
            items=self.items
        )
    
    def add_score(self, points):
        """Return new state with updated score"""
        return GameState(
            self.player_position,
            self.score + points,
            self.health,
            self.items
        )
    
    def collect_item(self, item):
        """Return new state with added item"""
        return GameState(
            self.player_position,
            self.score,
            self.health,
            self.items + (item,)
        )
    
    def take_damage(self, damage):
        """Return new state with reduced health"""
        return GameState(
            self.player_position,
            self.score,
            max(0, self.health - damage),
            self.items
        )

# Usage - each action creates a new state
state1 = GameState(player_position=(0, 0), score=0, health=100, items=())
state2 = state1.move_player(5, 3)
state3 = state2.collect_item('sword')
state4 = state3.add_score(50)
state5 = state4.take_damage(20)

# Can easily rewind to any previous state!
print(state1.health)  # 100
print(state5.health)  # 80

# Great for implementing undo/redo
state_history = [state1, state2, state3, state4, state5]
```

### Example 3: Configuration Management

```python
@dataclass(frozen=True)
class AppConfig:
    database_url: str
    api_key: str
    debug_mode: bool
    max_connections: int
    timeout: int
    
    def with_debug(self, enabled):
        """Return config with debug mode toggled"""
        return AppConfig(
            self.database_url,
            self.api_key,
            enabled,
            self.max_connections,
            self.timeout
        )
    
    def with_timeout(self, timeout):
        """Return config with new timeout"""
        return AppConfig(
            self.database_url,
            self.api_key,
            self.debug_mode,
            self.max_connections,
            timeout
        )

# Create base config
base_config = AppConfig(
    database_url='postgres://localhost/mydb',
    api_key='secret123',
    debug_mode=False,
    max_connections=10,
    timeout=30
)

# Create variations for different environments
dev_config = base_config.with_debug(True).with_timeout(60)
prod_config = base_config  # Use base as-is

# Original unchanged - can be reused
print(base_config.debug_mode)  # False
print(dev_config.debug_mode)   # True
```

## Benefits of Immutability

### 1. **No Unexpected Side Effects**
```python
def calculate_total(items):
    """Safe - can't modify items"""
    return sum(item['price'] * item['quantity'] for item in items)

# Can call this without worrying about data changes
items = [{'name': 'apple', 'price': 1.5, 'quantity': 5}]
total = calculate_total(items)
# items is guaranteed to be unchanged
```

### 2. **Easy to Reason About**
```python
# With immutability, you know user never changes
user = {'name': 'Alice', 'age': 25}
process_user(user)
send_email(user)
save_to_db(user)
# user still has the same values
```

### 3. **Thread-Safe by Default**
```python
from concurrent.futures import ThreadPoolExecutor

@dataclass(frozen=True)
class Data:
    value: int

# Safe to share across threads - can't be modified
data = Data(42)

def process(d):
    return d.value * 2

with ThreadPoolExecutor(max_workers=4) as executor:
    results = list(executor.map(process, [data] * 10))
    # No race conditions!
```

### 4. **Time Travel / Undo-Redo**
```python
# Keep history of all states
class Editor:
    def __init__(self, initial_text):
        self.history = [initial_text]
        self.current_index = 0
    
    def edit(self, new_text):
        # Add new state to history
        self.history = self.history[:self.current_index + 1]
        self.history.append(new_text)
        self.current_index += 1
    
    def undo(self):
        if self.current_index > 0:
            self.current_index -= 1
        return self.history[self.current_index]
    
    def redo(self):
        if self.current_index < len(self.history) - 1:
            self.current_index += 1
        return self.history[self.current_index]

editor = Editor("Hello")
editor.edit("Hello World")
editor.edit("Hello World!")
print(editor.undo())  # "Hello World"
print(editor.undo())  # "Hello"
print(editor.redo())  # "Hello World"
```

### 5. **Caching and Memoization**
```python
from functools import lru_cache

# Only works safely with immutable arguments
@lru_cache(maxsize=128)
def expensive_calculation(data):
    """data must be immutable (tuple, not list)"""
    return sum(x ** 2 for x in data)

# Safe with tuple
result = expensive_calculation((1, 2, 3, 4, 5))

# Would break with list - lists can't be hashed
# expensive_calculation([1, 2, 3])  # TypeError
```

## Performance Considerations

### When Immutability is Slower
```python
# ❌ Inefficient: Creating many intermediate lists
result = []
for i in range(10000):
    result = result + [i]  # Creates new list each time!
```

### Optimizations

```python
# ✅ Build mutable, return immutable
def build_list(n):
    """Build with list, return as tuple"""
    result = []  # Mutable during construction
    for i in range(n):
        result.append(i)
    return tuple(result)  # Immutable return value

# ✅ Use generators for lazy evaluation
def process_items(items):
    """Generator - doesn't create intermediate lists"""
    for item in items:
        yield item * 2

# ✅ Structural sharing (advanced)
# Libraries like 'pyrsistent' provide efficient immutable data structures
from pyrsistent import pvector

v1 = pvector([1, 2, 3, 4, 5])
v2 = v1.append(6)  # Shares structure with v1 - efficient!
```

### When to Use Mutable Approach
```python
# Building large data structures
def load_large_dataset():
    """Use mutable during construction for performance"""
    data = []  # Mutable
    with open('large_file.txt') as f:
        for line in f:
            data.append(process_line(line))
    return tuple(data)  # Return immutable
```

## Libraries for Immutability

### pyrsistent
```python
# Efficient immutable data structures
from pyrsistent import pvector, pmap

# Immutable vector
v = pvector([1, 2, 3])
v2 = v.append(4)  # Returns new vector efficiently

# Immutable map
m = pmap({'a': 1, 'b': 2})
m2 = m.set('c', 3)  # Returns new map
```

### attrs / dataclasses
```python
import attr

@attr.s(frozen=True, auto_attribs=True)
class Point:
    x: int
    y: int

p = Point(10, 20)
# p.x = 30  # Error: frozen
```

## Common Patterns

### Update Helper
```python
def update(obj, **changes):
    """Generic update function for dictionaries"""
    return {**obj, **changes}

user = {'name': 'Alice', 'age': 25}
updated = update(user, age=26, city='NYC')
```

### Builder Pattern
```python
@dataclass(frozen=True)
class User:
    name: str
    age: int
    email: str
    city: str = 'Unknown'
    
    def with_name(self, name):
        return User(name, self.age, self.email, self.city)
    
    def with_age(self, age):
        return User(self.name, age, self.email, self.city)
    
    def with_email(self, email):
        return User(self.name, self.age, email, self.city)
    
    def with_city(self, city):
        return User(self.name, self.age, self.email, city)

# Fluent API
user = (User('Alice', 25, 'alice@example.com')
        .with_city('NYC')
        .with_age(26))
```

## Practice Exercises

1. Refactor a class that uses mutable state to use immutable data structures
2. Implement an immutable Stack with push, pop, and peek operations
3. Create an immutable linked list with add and remove operations
4. Build a configuration system that supports immutable updates
5. Implement a simple state machine using immutable states

## Key Takeaways

- **Immutability** means data can't be changed after creation
- **Create new** data structures instead of modifying existing ones
- Use **tuples** instead of lists, **frozen dataclasses** instead of regular classes
- **Deep copies** may be needed for nested structures
- Immutability enables **safe concurrency**, **easy undo/redo**, and **predictable code**
- Balance **performance** vs immutability - build mutably, return immutably
- Python has built-in immutable types: `tuple`, `frozenset`, `str`, numbers
- Libraries like **pyrsistent** provide efficient immutable collections

---

**Previous Topic:** [1. Pure Functions](01-pure-functions.md)  
**Next Topic:** [3. First-Class and Higher-Order Functions](03-first-class-and-higher-order-functions.md)
