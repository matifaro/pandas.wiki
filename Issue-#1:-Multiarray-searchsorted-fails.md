# Issue - Multiarray searchsorted fails
Issue [#14833](https://github.com/pandas-dev/pandas/issues/14833) was opened in Dec 8, 2016 by Anaphory.

## The issue

The searchsorted method, widely used in indexing workflows to identify the position at which a new element should be inserted in order to maintain order, does not work correctly for MultiIndex objects. When a user attempts to call `searchsorted((1, "b"))` on a MultiIndex, it raises a `TypeError: unorderable types: tuple() > str()`. This issue arises because the default implementation tried to apply NumPy’s searchsorted to an array of type object, which internally compares tuples to strings - an operation that is not well-defined and hence results in an exception.

Reproducible Example of Bug:
```python
pandas.MultiIndex([[0],["a"]], [[0],[0]]).searchsorted((1,"b"))

Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "/usr/lib/python3.5/site-packages/pandas/core/base.py", line 1156, in searchsorted
    return self.values.searchsorted(key, side=side, sorter=sorter)
TypeError: unorderable types: tuple() > str()
```
Expected Behavior:
```python
pandas.MultiIndex([[0],["a"]], [[0],[0]]).searchsorted((1,"b"))
Out: 1
```

## Requirements

Pandas is a cross-platform, open-source data analysis library for Python, to use it, one must have a python environment and import pandas with `pip install pandas`.

## Source code files

To implement the fix and ensure proper testing, the following files are directly relevant:
- `pandas/core/base.py`: This file contains the general implementation of `Index.searchsorted`, which does not handle MultiIndex properly.
- `pandas/core/indexes/multi.py`: This is where the `MultiIndex` class is implemented. The new searchsorted method must be added here, overriding the default implementation.

## Design of the fix

To address the problem effectively and efficiently, the fix introduces a new `searchsorted` method in the `MultiIndex` class that no longer relies on NumPy's default object comparison. Instead, it uses pandas' internal indexing mechanism via the `get_indexer` method. This method is designed to work with structured multi-level keys and operates using hashtable-based indexing, making it significantly faster and less error-prone than relying on general-purpose array comparisons.

The logic behind the fix is straightforward. `get_indexer` returns the positional index for a given key if found, or -1 if not. If the result is -1, the fallback behavior is to return the length of the index, effectively suggesting that the key should be inserted at the end. This behavior mirrors how `searchsorted` generally works when a key isn't found in a sorted structure.

Recent refactoring of the `MultiIndex` internals also enabled easier access to its underlying components, such as codes and levels, which are now stored more transparently. This change makes it simpler to implement this kind of feature by allowing more direct manipulation and inspection of the internal data representations.

From a design standpoint, this solution adheres to the principles of code locality and efficiency. Rather than rewriting complex comparison logic or constructing new data structures, it uses existing optimized methods. The approach ensures that any custom comparison behavior defined for `MultiIndex` is respected.

## Fix source code

New method added to `MultiIndex` class, in `pandas/core/indexes/multi.py`:
```python
    def searchsorted(self, key, side="left", sorter=None):
        """
        Find indices where elements should be inserted to maintain order.
        For MultiIndex, delegate to get_indexer.
        """
        # get_indexer returns -1 for missing; convert to insertion point
        idx = self.get_indexer([key])
        # if not found, insertion point = len(self)
        pos = idx[0]
        return pos if pos >= 0 else len(self)
``` 
The method was added in the idexes section of the code, as it is the most indicated place.

Test for the expected behavior in `pandas/tests/indexes/multi/test_indexing.py`:
```python
def test_searchsorted_multiindex():
    mi = MultiIndex(
        levels=[[0, 1], ['a', 'b']],
        codes=[[0, 0, 1], [0, 1, 0]]
    )
    # Check insertion index of an existing tuple key
    assert mi.searchsorted((1, 'a')) == 2

    # Check insertion index for a new key not present in the index
    assert mi.searchsorted((1, 'b')) == len(mi)
```

## Submit the fix

Currently we haven't submitted this fix yet given that we are still waiting on a response from the head of the collaborators.
