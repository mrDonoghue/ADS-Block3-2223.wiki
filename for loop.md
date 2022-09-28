# for loop
1. [Basic looping through a list](#basic-looping-through-a-list)
2. [Looping through a list but you also need the index, i](#looping-through-a-list-but-you-also-need-the-index-i)
3. [Looping through 2 parallel lists, l and m](#looping-through-2-parallel-lists-l-and-m)
4. [Looping through 2 parallel lists but you also need the index, i](#looping-through-2-parallel-lists-but-you-also-need-the-index-i)
5. [Looping through numbers](#looping-through-numbers)
   1. [Looping n times](#looping-n-times)
   2. [Looping between a and b (NOT including b)](#looping-between-a-and-b-not-including-b)
   3. [Looping between a and b, skipping by 2](#looping-between-a-and-b-skipping-by-2)
   4. [Looping from b to a (NOT including a), in reverse order (a < b)](#looping-from-b-to-a-not-including-a-in-reverse-order-a--b)


## Basic looping through a list
Suppose we have a list `l = ["egg", 42, False]`. We can iterate through elements of the list by:
```python
for item in l:
    print(item)
```

Each time around the loop, `item` will store a new item in the list. (The first time it stores `"egg"`, the next time `42`, and the last time `False`.)



## Looping through a list but you also need the index, i
```python
for i, item in enumerate(l):
    print(i, item)
```
Outputs:
```
0 egg
1 42
2 True
```


## Looping through 2 parallel lists, l and m
```python
m = ["yum", "enlightening", "satisfying"]
for litem, mitem in zip(l,m):
    print(litem, mitem)
```
Outputs:
```
egg yum
42 enlightening
True satisfying
```


## Looping through 2 parallel lists but you also need the index, i
```python
for i, (litem, mitem) in enumerate(zip(l, m)):
    print(i, item, mitem)
```
Outputs:
```
0 egg yum
1 42 enlightening
2 True satisfying
```

## Looping through numbers

### Looping n times
```python
for i in range(n):
    print(i)
```


### Looping between a and b (NOT including b)
```python
for i in range(a, b):
    print(i)
```

### Looping between a and b, skipping by 2
```python
for i in range(a, b, 2):
    print(i)
```

### Looping from b to a (NOT including a), in reverse order (a < b)
```python
for i in range(b, a, -1):
    print(i)
```
