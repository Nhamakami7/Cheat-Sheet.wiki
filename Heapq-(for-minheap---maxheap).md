Initialization
```
x = list()
h = heapq.heapify(x) # Transforms list x into heap, in-place, in linear time
```
Pushing onto heap
```
heapq.heappush(heap, item)
```
Getting smallest item from heap
```
heapq.heappop(heap) # Pops smallest item from heap
heap[0] # Returns smallest item from heap without popping
```
Popping and pushing at the same time
```
heapq.heapreplace(heap, item) # Pops and returns smallest item from heap and also pushes new item
```
Custom comparison
- if passing in tuple, first element is priority and defines sort order
