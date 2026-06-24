# `list.insert()`

Insert a **single** element **before** a given index.

```python
list.insert(i, x)
```

- `i` — the index the new element will sit at (it goes **before** the current element at `i`).
- `x` — the element to insert (added as **one** element, like `append`).
- **Returns:** `None` — the list is changed **in place**.
- **Time complexity:** O(n) — everything from index `i` onward shifts right by one.

---

## Basic use — insert before an index

```python
nums = [10, 20, 30]
nums.insert(1, 99)
print(nums)          # [10, 99, 20, 30]
```

The new element ends up **at** index `1`; the old element at `1` (and the rest) shift right.

## `insert(0, x)` — insert at the very beginning

```python
nums = [10, 20, 30]
nums.insert(0, 99)
print(nums)          # [99, 10, 20, 30]
```

## `insert(len(lst), x)` — same as append

```python
nums = [10, 20, 30]
nums.insert(len(nums), 99)   # index 3
print(nums)          # [10, 20, 30, 99]
```

## Index larger than the length — clamped to the end (NO error)

```python
nums = [10, 20, 30]
nums.insert(100, 99)
print(nums)          # [10, 20, 30, 99]
```

## Negative index — counts from the end

`insert(-1, x)` inserts **before the last** element (so `x` becomes the second-to-last).

```python
nums = [10, 20, 30]
nums.insert(-1, 99)
print(nums)          # [10, 20, 99, 30]
```

```python
nums = [10, 20, 30]
nums.insert(-2, 99)
print(nums)          # [10, 99, 20, 30]
```

## Very negative index — clamped to the beginning (NO error)

```python
nums = [10, 20, 30]
nums.insert(-100, 99)
print(nums)          # [99, 10, 20, 30]
```

> **Summary of bounds:** `insert` never raises `IndexError`.
> Index `>= len`  → inserted at the end.
> Index `<= -len` → inserted at the start.

## Like `append`, it inserts exactly ONE element

```python
nums = [1, 2, 3]
nums.insert(1, [9, 9])
print(nums)          # [1, [9, 9], 2, 3]
```

## It returns `None` — do NOT assign the result

```python
nums = [1, 2, 3]
nums = nums.insert(0, 9)   # WRONG: insert returns None
print(nums)                # None
```

## Needs exactly two arguments

```python
nums = [1, 2, 3]
nums.insert(1)        # TypeError: insert expected 2 arguments, got 1
```
