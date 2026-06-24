# `list.sort()`

Sort a list **in place** (the list itself is reordered).

```python
list.sort(*, key=None, reverse=False)
```

- `key` — a one-argument function used to derive a comparison value for each item.
- `reverse` — if `True`, sort high → low.
- **Returns:** `None` — the list is changed **in place**.
- **Stable:** items that compare equal keep their original relative order.
- **Time complexity:** O(n log n).
- Works on **lists only** (it is a list method). For other iterables use [`sorted()`](07_sorted.md).

---

## Basic ascending sort

```python
nums = [3, 1, 2]
nums.sort()
print(nums)          # [1, 2, 3]
```

## Descending with `reverse=True`

```python
nums = [3, 1, 2]
nums.sort(reverse=True)
print(nums)          # [3, 2, 1]
```

## It returns `None` — do NOT assign the result

A very common bug:

```python
nums = [3, 1, 2]
nums = nums.sort()   # WRONG: sort returns None
print(nums)          # None   (list is lost)
```

Correct: call it as a statement, then use `nums`.

```python
nums = [3, 1, 2]
nums.sort()
print(nums)          # [1, 2, 3]
```

## `key=` — sort by a derived value

Sort by length:

```python
words = ["banana", "kiwi", "apple"]
words.sort(key=len)
print(words)         # ['kiwi', 'apple', 'banana']   (4, 5, 6 chars)
```

Sort by the second element of each tuple:

```python
pairs = [("a", 3), ("b", 1), ("c", 2)]
pairs.sort(key=lambda p: p[1])
print(pairs)         # [('b', 1), ('c', 2), ('a', 3)]
```

## Strings sort by Unicode code point — uppercase before lowercase

```python
words = ["banana", "Cherry", "apple"]
words.sort()
print(words)         # ['Cherry', 'apple', 'banana']   ('C'=67 < 'a'=97 < 'b'=98)
```

Case-insensitive sort with `key=str.lower`:

```python
words = ["banana", "Cherry", "apple"]
words.sort(key=str.lower)
print(words)         # ['apple', 'banana', 'Cherry']
```

## The sort is stable

Items with equal keys stay in their input order:

```python
pairs = [("a", 1), ("b", 2), ("a", 0)]
pairs.sort(key=lambda p: p[0])
print(pairs)         # [('a', 1), ('a', 0), ('b', 2)]   (the two 'a's keep input order)
```

## Mixing incomparable types raises `TypeError`

```python
mixed = [1, "a", 2]
mixed.sort()         # TypeError: '<' not supported between instances of 'str' and 'int'
```

---

### `sort()` vs `sorted()`

```python
nums = [3, 1, 2]

nums.sort()          # in place, returns None, ONLY works on lists
print(nums)          # [3, 1, 2] -> [1, 2, 3]

nums = [3, 1, 2]
new = sorted(nums)   # returns a NEW list, original untouched, works on ANY iterable
print(new)           # [1, 2, 3]
print(nums)          # [3, 1, 2]
```
