# ByteBites — UML Class Diagram

## Class Diagram

```
┌─────────────────────────────────┐
│            Customer             │
├─────────────────────────────────┤
│ - name: str                     │
│ - purchase_history: list[Order] │
├─────────────────────────────────┤
│ + __init__(name: str)           │
│ + add_purchase(order: Order)    │
│ + get_history(): list[Order]    │
└─────────────────────────────────┘
           | records (0..*)
           ▼
┌─────────────────────────────────┐
│              Order              │
├─────────────────────────────────┤
│ - items: list[FoodItem]         │
├─────────────────────────────────┤
│ + __init__()                    │
│ + add_item(item: FoodItem)      │
│ + compute_total(): float        │
└─────────────────────────────────┘
           | contains (1..*)
           ▼
┌─────────────────────────────────┐
│            FoodItem             │
├─────────────────────────────────┤
│ - name: str                     │
│ - price: float                  │
│ - category: str                 │
│ - rating: float                 │
├─────────────────────────────────┤
│ + __init__(name: str,           │
│            price: float,        │
│            category: str,       │
│            rating: float)       │
│ + __str__(): str                │
└─────────────────────────────────┘
           ▲
           | holds (0..*)
┌─────────────────────────────────┐
│              Menu               │
├─────────────────────────────────┤
│ - items: list[FoodItem]         │
├─────────────────────────────────┤
│ + __init__()                    │
│ + add_item(item: FoodItem)      │
│ + filter_by_category(           │
│      category: str              │
│  ): list[FoodItem]              │
└─────────────────────────────────┘
```

## Relationships

| Relationship | From | To | Multiplicity | Description |
|---|---|---|---|---|
| Association | `Customer` | `Order` | 0..* | A customer records zero or more past orders in their purchase history |
| Aggregation | `Order` | `FoodItem` | 1..* | An order groups one or more selected food items into a single transaction |
| Aggregation | `Menu` | `FoodItem` | 0..* | A menu holds the full collection of available food items |

## Class Responsibilities

### Customer
- Tracks a registered user's identity (`name`)
- Maintains `purchase_history` as a list of completed `Order` objects
- `add_purchase(order)` appends a completed order to history
- `get_history()` returns all past orders for verification that the user is real

### FoodItem
- Represents a single sellable item with `name`, `price`, `category`, and `rating`
- Shared entity referenced by both `Menu` (catalog) and `Order` (transaction)
- `category` enables filtering (e.g. `"Drinks"`, `"Desserts"`)

### Menu
- Manages the full collection of `FoodItem` objects
- `add_item(item)` registers a new item in the catalog
- `filter_by_category(category)` returns only items matching the given category string

### Order
- Groups selected `FoodItem` objects into one transaction
- `add_item(item)` adds a chosen item to the order
- `compute_total()` sums `item.price` across all items and returns the total cost

## Notes
- `FoodItem` is the central shared entity — both `Menu` and `Order` hold references to it
- `Menu` and `Order` use **aggregation** (not composition) because `FoodItem` objects exist independently of any single menu or order
- `Customer.purchase_history` holds `Order` objects (not raw item lists) so the full transaction context is preserved
