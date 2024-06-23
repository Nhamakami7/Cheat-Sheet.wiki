## List methods
### Sorting in place
`list.sort(reverse=True|False, key=myFunc)`

### Returning a new sorted list
```
from functools import cmp_to_key
sortedList = sorted(mylist, key=cmp_to_key(compare))
```

### Custom comparator examples
```
def myFunc(e):
  return e['year']

def compare(item1, item2):
```

