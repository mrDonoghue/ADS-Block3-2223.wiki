# while loop

Are you sure you want to be here? You don't want a [[for loop]]?

The most common use case for a while loop is when we don't know how many times the loop will run.

## Forever loop

Annoying sibling bot (infinitely echoes what the user says):
```python
while True:
    ans = input()
    print(ans)
```

## Loop until 1

```python
while num > 1:
    print(num)
    num //= 2 # int-divides by 2, e.g., 5 // 2 becomes 2
```

If num is 17 will output:
```
17
8
4
2
```

