### Dict
Initialization
```
d = dict()
d = {key1: value1, key2: value2}
```
Insertion
```
d[key] = value
```
Access
```
var = d[key] # Raises error if key not found
var = d.get(key) # Returns none if key not found
```
Iteration
```
d.items() # Returns list of key value pairs
d.keys() # Returns list of dict's keys
d.values() # Returns list of dict's values
```
Deletion
```
d.pop(key) # Removes element with specified key
d.popitem() # Removes last inserted key value pair
```
