# Sorting

## sort0
```
while no swaps in a pass:
   go through each adjacent pair
      if the left is bigger than the right, swap
```

### interesting note
* quite fast for nearly sorted arrays

## sort1
```
for i = [0,..., n):
    indexOfSmallest = i
    for j = [i+1 ,...,n):
        if a[j] < a[indexOfSmallest]:
            indexOfSmallest = j
    swap(a, i, indexOfSmallest)
```

## sort3
TBD

## sort4
```
pick one
partition the others "around" that one, forming two new "sub-arrays"
recursively do that for each sub-array (we can stop for subarrays of length 1 or less)
```