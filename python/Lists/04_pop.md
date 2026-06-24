# `list.pop()`

Remove the item at a given index **and return it**. This is the only removal operation
that hands the value back to you.

```python
list.pop()           # remove & return the LAST item
list.pop(i)          # remove & return the item at index i
```

- `i` — optional index. Defaults to `-1` (the last item).
- **Returns:** the removed element.
- **Time complexity:** O(1) for the last item; O(n) for an arbitrary index (items shift left).

---

## `pop()` — remove and return the last item

```python
nums = [10, 20, 30]
x = nums.pop()
print(x)             # 30
print(nums)          # [10, 20]
```

## `pop(i)` — remove and return the item at index `i`

```python
nums = [10, 20, 30, 40]
x = nums.pop(2)
print(x)             # 30
print(nums)          # [10, 20, 40]
```

## `pop(0)` — remove and return the first item

```python
nums = [10, 20, 30]
x = nums.pop(0)
print(x)             # 10
print(nums)          # [20, 30]
```

> Popping from the front is O(n). If you frequently remove from the left, use
> `collections.deque` and its `popleft()` (O(1)).

## `pop(-1)` — same as `pop()`

```python
nums = [10, 20, 30]
x = nums.pop(-1)
print(x)             # 30
print(nums)          # [10, 20]
```

## `pop(-2)` — negative indices count from the end

```python
nums = [10, 20, 30]
x = nums.pop(-2)
print(x)             # 20
print(nums)          # [10, 30]
```

## Out-of-range index raises `IndexError`

```python
nums = [10, 20, 30]
nums.pop(5)          # IndexError: pop index out of range
```

## Popping from an empty list raises `IndexError`

```python
nums = []
nums.pop()           # IndexError: pop from empty list
```

## You may ignore the return value

`pop` is happy to be used just to remove; you don't have to capture what it returns.

```python
nums = [10, 20, 30]
nums.pop()           # last item discarded
print(nums)          # [10, 20]
```

## Common pattern — drain a list

```python
stack = [1, 2, 3]
while stack:
    print(stack.pop())   # 3, then 2, then 1
print(stack)             # []
```

---

### `pop` vs `remove` vs `del`

```python
nums = [10, 20, 30]

nums.pop(1)          # removes BY INDEX (1), returns 20
nums.remove(30)      # removes BY VALUE (30), returns None
del nums[0]          # removes BY INDEX (0), returns nothing
```
