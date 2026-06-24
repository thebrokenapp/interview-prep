# Python Lists — Adding & Removing Elements

Precise tutorials for the core methods used to add and remove items from a `list`.
Every example shows the exact code and the exact result.

## Tutorials

| # | Method / Statement | What it does | Returns |
|---|--------------------|--------------|---------|
| 1 | [`.append()`](01_append.md) | Add one item to the end | `None` (in place) |
| 2 | [`.insert()`](02_insert.md) | Add one item at a given index | `None` (in place) |
| 3 | [`del`](03_del.md) | Delete item(s) by index or slice | — (statement) |
| 4 | [`.pop()`](04_pop.md) | Remove **and return** an item by index | the removed item |
| 5 | [`.remove()`](05_remove.md) | Remove the first item **by value** | `None` (in place) |

## Quick comparison

| Operation | Selects by | Removes/Adds | Returns the item? | Error when not found |
|-----------|-----------|--------------|-------------------|----------------------|
| `lst.append(x)` | — | adds `x` at end | No (`None`) | — |
| `lst.insert(i, x)` | index | adds `x` before `i` | No (`None`) | never errors |
| `del lst[i]` | index | removes | No | `IndexError` |
| `lst.pop(i)` | index | removes | **Yes** | `IndexError` |
| `lst.remove(x)` | value | removes | No (`None`) | `ValueError` |

> **Key idea:** `append`/`insert`/`del`/`pop` work by **index/position**; `remove` works by **value**.
> Only `pop` gives you the removed element back.
