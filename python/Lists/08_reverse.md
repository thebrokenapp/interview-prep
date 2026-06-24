# `list.reverse()`

Reverse the order of a list **in place**. This **flips** the list — it does **not** sort it.

```python
list.reverse()
```

- Takes **no arguments**.
- **Returns:** `None` — the list is changed **in place**.
- **Time complexity:** O(n).

---

## Basic use

```python
nums = [1, 2, 3]
nums.reverse()
print(nums)          # [3, 2, 1]
```

## It reverses order — it does NOT sort

```python
nums = [3, 1, 2]
nums.reverse()
print(nums)          # [2, 1, 3]   (just the input flipped end-to-end, NOT sorted)
```

## It returns `None` — do NOT assign the result

```python
nums = [1, 2, 3]
nums = nums.reverse()   # WRONG: reverse returns None
print(nums)             # None
```

Correct:

```python
nums = [1, 2, 3]
nums.reverse()
print(nums)             # [3, 2, 1]
```

## Takes no arguments

```python
nums = [1, 2, 3]
nums.reverse(True)      # TypeError: list.reverse() takes no arguments (1 given)
```

---

## Three ways to reverse — know the difference

### 1. `list.reverse()` — in place, returns `None`

```python
nums = [1, 2, 3]
nums.reverse()
print(nums)             # [3, 2, 1]   (original mutated)
```

### 2. Slicing `[::-1]` — returns a NEW list, original unchanged

```python
nums = [1, 2, 3]
rev = nums[::-1]
print(rev)              # [3, 2, 1]
print(nums)             # [1, 2, 3]   (unchanged)
```

### 3. `reversed()` — returns a lazy ITERATOR, original unchanged

```python
nums = [1, 2, 3]
it = reversed(nums)
print(it)               # <list_reverseiterator object at 0x...>
print(list(it))         # [3, 2, 1]   (materialize with list())
print(nums)             # [1, 2, 3]   (unchanged)
```

`reversed()` is ideal for looping without building a new list:

```python
for x in reversed([1, 2, 3]):
    print(x)            # 3, then 2, then 1
```

| Approach | Mutates original? | Returns |
|---|---|---|
| `lst.reverse()` | **Yes** | `None` |
| `lst[::-1]` | No | a new list |
| `reversed(lst)` | No | an iterator |
