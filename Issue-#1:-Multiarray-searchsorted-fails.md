# Issue - Multiarray searchsorted fails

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

aaa

## Design of the fix

aaa

## Source code files

aaa

## Fix source code

aaa

## Submit the fix

Currently we haven't submitted this fix yet given that we are still waiting on a response from the head of the collaborators.
