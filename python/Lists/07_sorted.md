# `sorted()`

Return a **new** sorted **list** from any iterable. The original is left unchanged.

```python
sorted(iterable, *, key=None, reverse=False)
```

- `iterable` — any iterable (list, tuple, string, set, dict, range, generator, ...).
- `key` / `reverse` — same meaning as in [`list.sort()`](06_sort.md).
- **Returns:** a brand-new `list` (always a list, regardless of the input type).
- **Stable** and **O(n log n)**, just like `.sort()`.
- It is a **built-in function**, not a method — call `sorted(x)`, not `x.sorted()`.

---

## Basic use — original stays unchanged

```python
nums = [3, 1, 2]
result = sorted(nums)
print(result)        # [1, 2, 3]
print(nums)          # [3, 1, 2]   (unchanged — this is the key difference vs .sort())
```

## Works on any iterable, and always returns a list

```python
print(sorted((3, 1, 2)))     # [1, 2, 3]        from a tuple -> list
print(sorted("dbca"))        # ['a', 'b', 'c', 'd']   from a string -> list of chars
print(sorted({3, 1, 2}))     # [1, 2, 3]        from a set -> list
```

## Sorting a dict sorts its KEYS

```python
d = {"b": 1, "a": 2, "c": 3}
print(sorted(d))             # ['a', 'b', 'c']
```

Sort by value instead:

```python
d = {"b": 1, "a": 2, "c": 3}
print(sorted(d, key=d.get))  # ['b', 'a', 'c']   (keys ordered by their values 1,2,3)
```

## `reverse=True`

```python
print(sorted([1, 2, 3], reverse=True))   # [3, 2, 1]
```

## `key=` — derive the comparison value

```python
words = ["banana", "kiwi", "apple"]
print(sorted(words, key=len))            # ['kiwi', 'apple', 'banana']
```

```python
words = ["banana", "Cherry", "apple"]
print(sorted(words, key=str.lower))      # ['apple', 'banana', 'Cherry']
```

## Sort by multiple criteria with a tuple key

Sort by length, then alphabetically for ties:

```python
words = ["bb", "aa", "c", "a"]
print(sorted(words, key=lambda w: (len(w), w)))   # ['a', 'c', 'aa', 'bb']
```

## You normally DO capture the return value

Unlike `.sort()`, `sorted()` returns the result — using it as a bare statement does nothing useful:

```python
nums = [3, 1, 2]
sorted(nums)         # result is thrown away; nums is unchanged
print(nums)          # [3, 1, 2]
```

---

### When to use which

| | `list.sort()` | `sorted()` |
|---|---|---|
| Modifies original | **Yes** (in place) | No |
| Returns | `None` | a **new** list |
| Input types | lists only | any iterable |
| Use when | you don't need the old order | you must keep the original |
