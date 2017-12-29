# Dictionaries
## Slice by key
```
def dslice(d: Dict[str, str], keys: List(str)) -> Dict[str, str]:
    return {k: d[k] for k in keys if k in d}
```

## Merge
```
>>> foo = dict(a=1, b=2, c=3)
>>> bar = dict(c=9, d=25)
>>> {**bar, **foo}
{'c': 3, 'd': 25, 'a': 1, 'b': 2}

>>> dict(a=1000, **foo)  #  fails on duplicate keys
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: type object got multiple values for keyword argument 'a'

>>> {'a': 1000, **foo}  #  does not fail on duplicate keys
{'a': 1, 'b': 2, 'c': 3}
```