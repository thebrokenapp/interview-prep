# Python Lists

Precise tutorials for the core operations on a `list`.
Every example shows the exact code and the exact result.

## Adding & removing elements

| # | Method / Statement | What it does | Returns |
|---|--------------------|--------------|---------|
| 1 | [`.append()`](01_append.md) | Add one item to the end | `None` (in place) |
| 2 | [`.insert()`](02_insert.md) | Add one item at a given index | `None` (in place) |
| 3 | [`del`](03_del.md) | Delete item(s) by index or slice | — (statement) |
| 4 | [`.pop()`](04_pop.md) | Remove **and return** an item by index | the removed item |
| 5 | [`.remove()`](05_remove.md) | Remove the first item **by value** | `None` (in place) |

## Ordering & inspection

| # | Operation | What it does | Returns |
|---|-----------|--------------|---------|
| 6 | [`.sort()`](06_sort.md) | Sort the list **in place** | `None` (in place) |
| 7 | [`sorted()`](07_sorted.md) | Sort any iterable into a **new** list | a new `list` |
| 8 | [`.reverse()`](08_reverse.md) | Reverse the order **in place** | `None` (in place) |
| 9 | [`len()`](09_len.md) | Count the items | an `int` |

## Quick comparison — add / remove

| Operation | Selects by | Removes/Adds | Returns the item? | Error when not found |
|-----------|-----------|--------------|-------------------|----------------------|
| `lst.append(x)` | — | adds `x` at end | No (`None`) | — |
| `lst.insert(i, x)` | index | adds `x` before `i` | No (`None`) | never errors |
| `del lst[i]` | index | removes | No | `IndexError` |
| `lst.pop(i)` | index | removes | **Yes** | `IndexError` |
| `lst.remove(x)` | value | removes | No (`None`) | `ValueError` |

> **Key idea:** `append`/`insert`/`del`/`pop` work by **index/position**; `remove` works by **value**.
> Only `pop` gives you the removed element back.

## Quick comparison — in place vs new object

| Operation | Mutates original? | Returns | Is a... |
|-----------|-------------------|---------|---------|
| `lst.sort()` | **Yes** | `None` | list **method** |
| `sorted(lst)` | No | a new `list` | built-in **function** |
| `lst.reverse()` | **Yes** | `None` | list **method** |
| `lst[::-1]` | No | a new `list` | slice |
| `reversed(lst)` | No | an iterator | built-in **function** |
| `len(lst)` | No | an `int` | built-in **function** |

> **Methods that change the list in place return `None`** (`append`, `insert`, `pop` aside,
> `remove`, `sort`, `reverse`). Never write `lst = lst.sort()` — you'll lose the list.
