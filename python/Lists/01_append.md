# `list.append()`

Add a **single** element to the **end** of a list.

```python
list.append(x)
```

- `x` — any object (number, string, list, dict, ...). It is added as **one** element.
- **Returns:** `None` — the list is changed **in place**.
- **Time complexity:** O(1) amortized.

---

## Basic use

```python
nums = [1, 2, 3]
nums.append(4)
print(nums)          # [1, 2, 3, 4]
```

## It always adds exactly ONE element

Even if the argument is a list, the whole list is added as a single nested element.

```python
nums = [1, 2, 3]
nums.append([4, 5])
print(nums)          # [1, 2, 3, [4, 5]]
print(len(nums))     # 4   (not 5)
print(nums[3])       # [4, 5]
```

> To add the *items* of another iterable individually, use `.extend()` instead:
> ```python
> nums = [1, 2, 3]
> nums.extend([4, 5])
> print(nums)        # [1, 2, 3, 4, 5]
> ```

## It returns `None` — do NOT assign the result

A very common bug:

```python
nums = [1, 2, 3]
nums = nums.append(4)   # WRONG: append returns None
print(nums)             # None   (you just lost your list!)
```

Correct: call it as a statement.

```python
nums = [1, 2, 3]
nums.append(4)
print(nums)             # [1, 2, 3, 4]
```

## Exactly one argument

```python
nums = [1, 2, 3]
nums.append(4, 5)       # TypeError: append() takes exactly one argument (2 given)
```

## Appending different types is fine

```python
items = []
items.append(1)
items.append("two")
items.append([3])
items.append({"k": 4})
print(items)            # [1, 'two', [3], {'k': 4}]
```

## Watch out: appending the same reference

Appending a mutable object stores a **reference**, not a copy.

```python
row = [0, 0]
grid = []
grid.append(row)
grid.append(row)        # same object appended twice
row[0] = 9
print(grid)             # [[9, 0], [9, 0]]   — both changed!
```

Append a copy to keep them independent:

```python
row = [0, 0]
grid = []
grid.append(row[:])     # or list(row) / row.copy()
grid.append(row[:])
row[0] = 9
print(grid)             # [[0, 0], [0, 0]]
```
