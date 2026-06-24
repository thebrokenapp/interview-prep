# `list.remove()`

Remove the **first** item whose **value** equals `x`.

```python
list.remove(x)
```

- `x` — the **value** to search for and remove (not an index).
- **Returns:** `None` — the list is changed **in place**.
- **Time complexity:** O(n) — it scans from the left to find `x`, then shifts items.

---

## Basic use — removes by value

```python
nums = [10, 20, 30]
nums.remove(20)
print(nums)          # [10, 30]
```

## Removes only the FIRST matching occurrence

```python
nums = [1, 2, 3, 2, 2]
nums.remove(2)
print(nums)          # [1, 3, 2, 2]   — only the first 2 is gone
```

## Value not present raises `ValueError`

```python
nums = [1, 2, 3]
nums.remove(99)      # ValueError: list.remove(x): x not in list
```

Guard with a membership check if the value might be missing:

```python
nums = [1, 2, 3]
if 99 in nums:
    nums.remove(99)
print(nums)          # [1, 2, 3]   — no error
```

## It takes a VALUE, not an index — a classic mistake

```python
nums = [10, 20, 30]
nums.remove(1)       # ValueError: 1 is not in the list
                     # (there is no element equal to 1; index 1 is irrelevant here)
```

To remove by index, use `pop` or `del`:

```python
nums = [10, 20, 30]
nums.pop(1)          # removes the element AT index 1 -> 20
# or
del nums[1]
```

## It returns `None` — do NOT assign the result

```python
nums = [1, 2, 3]
nums = nums.remove(2)   # WRONG: remove returns None
print(nums)             # None
```

## Removing all occurrences

`remove` only kills the first match. To remove every occurrence, filter instead:

```python
nums = [1, 2, 3, 2, 2]
nums = [x for x in nums if x != 2]
print(nums)          # [1, 3]
```

## Pitfall — removing while iterating

Mutating a list while looping over it skips elements:

```python
nums = [1, 2, 2, 3]
for x in nums:
    if x == 2:
        nums.remove(x)
print(nums)          # [1, 2, 3]   — a 2 survived! (indices shifted mid-loop)
```

Iterate over a copy, or build a new list instead:

```python
nums = [1, 2, 2, 3]
for x in nums[:]:        # loop over a copy
    if x == 2:
        nums.remove(x)
print(nums)          # [1, 3]
```

---

### `remove` vs `pop` vs `del`

```python
nums = [10, 20, 30, 20]

nums.remove(20)      # by VALUE, first match -> [10, 30, 20], returns None
nums.pop(0)          # by INDEX 0 -> returns 10, list [30, 20]
del nums[-1]         # by INDEX -1 -> [30]
```
