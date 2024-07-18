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
### Insertion
```
my_list = [1, 2, 3, 4]
my_list.insert(index, element)
```
### Deletion
```
my_list.remove(2) # Removes first occurrence of value
my_list.pop(i) # Removes element at index i
```
### Replacement
```
# Direct assignment
my_list[1] = 'a'

# Slicing
my_list[1:3] = ['x', 'y']

# List comprehension
my_list = ['a' if x == 2 else x for x in my_list]
```