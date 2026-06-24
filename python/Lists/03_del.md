# `del` statement

`del` is a **statement**, not a method. It removes items by **index** or **slice**, and can
also delete the whole variable.

```python
del list[i]          # remove the item at index i
del list[i:j]        # remove a slice
del list[i:j:k]      # remove an extended (step) slice
del list             # delete the variable name itself
```

- **Returns:** nothing — it is a statement, so you cannot assign its result.
- **Time complexity:** O(n) for index/slice removal (items shift left).

---

## Delete a single item by index

```python
nums = [10, 20, 30, 40]
del nums[1]
print(nums)          # [10, 30, 40]
```

## Negative index

```python
nums = [10, 20, 30, 40]
del nums[-1]
print(nums)          # [10, 20, 30]
```

## Out-of-range index raises `IndexError`

```python
nums = [10, 20, 30]
del nums[5]          # IndexError: list assignment index out of range
```

## Delete a slice

```python
nums = [0, 1, 2, 3, 4, 5]
del nums[1:4]        # remove indices 1,2,3
print(nums)          # [0, 4, 5]
```

## Delete from the start / to the end with open slices

```python
nums = [0, 1, 2, 3, 4, 5]
del nums[:2]         # remove first two
print(nums)          # [2, 3, 4, 5]
```

```python
nums = [0, 1, 2, 3, 4, 5]
del nums[3:]         # remove from index 3 to the end
print(nums)          # [0, 1, 2]
```

## Delete an extended slice (with a step)

```python
nums = [0, 1, 2, 3, 4, 5]
del nums[::2]        # remove every 2nd item: indices 0,2,4
print(nums)          # [1, 3, 5]
```

## Clear the whole list (slice of everything)

```python
nums = [1, 2, 3]
del nums[:]          # empties the list IN PLACE
print(nums)          # []
```

> `del nums[:]` differs from `del nums`: the first **empties** the list (the name still
> exists and any other references see `[]`); the second **deletes the name** entirely.

## `del nums` removes the variable itself

```python
nums = [1, 2, 3]
del nums
print(nums)          # NameError: name 'nums' is not defined
```

## Out-of-range slices do NOT error

Unlike a single index, slice bounds are clamped, so they never raise.

```python
nums = [1, 2, 3]
del nums[5:10]       # nothing to remove, but no error
print(nums)          # [1, 2, 3]
```

---

### `del nums[i]` vs `nums.pop(i)`

Both remove the item at index `i`. The difference:

```python
nums = [10, 20, 30]
x = nums.pop(1)      # pop RETURNS the removed value
print(x)             # 20

nums = [10, 20, 30]
del nums[1]          # del returns nothing — use it when you don't need the value
```
