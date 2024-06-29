## List methods
### Deep copy
```
copiedList = list[:]
```

### Sorting in place
```
list.sort(reverse=True|False, key=myFunc)
```

### Returning a new sorted list
```
# Example 1
sortedList = sorted(mylist, key=myFunc)

# Example 2
sortedList = sorted(myList, key=lambda x: x[0])
```

### Key example
```
def myFunc(e):
  return e['year']
```

### Comparators (now deprecated in Python3)
- return a negative value (< 0) when the left item should be sorted before the right item
- return a positive value (> 0) when the left item should be sorted after the right item
- return 0 when both the left and the right item have the same weight and should be ordered "equally" without precedence
```
def compare(item1, item2):
    return fitness(item1) - fitness(item2)

from functools import cmp_to_key
sortedList = sorted(mylist, key=cmp_to_key(compare))
```

