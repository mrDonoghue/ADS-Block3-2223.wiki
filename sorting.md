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

## sort 2
```
border = 1
while border < len(arr):
    insert(arr, border)
    border += 1

def insert(arr, index):
    i = index - 1
    newThing = arr[index]
    while arr[i] > newThing:
        arr[i+1] = arr[i]
        i -= 1
    arr[i+1] = newThing

```


## sort3
We will recursively sort the left half and right half of the array.

Once the left and right halves are sorted, we can relatively easily *merge* the two lists.


`sort3r` is a recursive helper function that's job is to sort `arr` from index `low` to `high` (NOT INCLUDING `high`) 

```
def sort3r(arr, low, high):
    if (arr form low to high is definitely already sorted because the range is so small):
        return
    mid = (high + low) // 2
    sort3r(arr, low, mid)
    sort3r(arr, mid, high)
    merge(arr, low, mid, high)
```

How should `sort3(arr)` use `sort3r(arr, low, high)` to do its job? We simply have to give it a good `low` and `high`.



At this point all that is left is `merge`

Conceptually, we can achieve this using the following process:
* Make an temporary new array big enough to hold `[low, high)`
*  start a "left finger" at `low`, a "right finger" at `mid`, and a "new finger" at 0 (for the temp array)
* while both left and right fingers are in valid range:
  * choose the lower of the two elements pointed to by the left and right fingers
  * put that element in temp array as indicated by "new finger"
  * "new finger" marches forward
  * whichever finger pointed at the smaller, moves forward
* since we stopped the above loop after *either* finger left its valid range, we must deal with the leftover elements from the range belonging to the other finger
* Thus, loop to deal with the left leftover
* loop to deal with the right leftover
* Copy all the now-sorted data from the temp array back to the original array

## sort4
```
pick one
partition the others "around" that one, forming two new "sub-arrays"
recursively do that for each sub-array (we can stop for subarrays of length 1 or less)
```