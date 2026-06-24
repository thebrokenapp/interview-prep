# `len()`

Return the number of items in a list.

```python
len(list)
```

- It is a **built-in function**, not a method — call `len(lst)`, not `lst.len()`.
- **Returns:** an `int` — the count of **top-level** items.
- **Time complexity:** O(1) — a list stores its length; nothing is counted on the fly.

---

## Basic use

```python
nums = [10, 20, 30]
print(len(nums))     # 3
```

## Empty list has length 0

```python
print(len([]))       # 0
```

## Counts TOP-LEVEL items only — nesting does not flatten

A nested list counts as a single element.

```python
nums = [1, [2, 3, 4], 5]
print(len(nums))     # 3   (not 5)
print(len(nums[1]))  # 3   (length of the inner list)
```

## `len()` works on many built-in types

```python
print(len("hello"))      # 5   (characters)
print(len((1, 2, 3)))    # 3   (tuple)
print(len({"a": 1, "b": 2}))  # 2   (dict -> number of keys)
print(len({1, 2, 2, 3})) # 3   (set -> unique elements)
print(len(range(10)))    # 10
```

## `len()` on a non-sized object raises `TypeError`

```python
len(5)       # TypeError: object of type 'int' has no len()
len(None)    # TypeError: object of type 'NoneType' has no len()
len(3.14)    # TypeError: object of type 'float' has no len()
```

---

## Common uses

### Index loop with `range(len(...))`

```python
nums = [10, 20, 30]
for i in range(len(nums)):
    print(i, nums[i])    # 0 10 / 1 20 / 2 30
```

> Often `enumerate` reads better: `for i, x in enumerate(nums): ...`

### The last index is `len(lst) - 1`

```python
nums = [10, 20, 30]
print(nums[len(nums) - 1])   # 30   (same as nums[-1])
```

### Checking for emptiness — prefer truthiness

```python
nums = []

# Works, but verbose:
if len(nums) == 0:
    print("empty")

# More Pythonic — an empty list is falsy:
if not nums:
    print("empty")

# And a non-empty list is truthy:
if nums:
    print("has items")
```
