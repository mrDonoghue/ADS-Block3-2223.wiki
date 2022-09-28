# defining functions
* Remember that we should define a function if there is a discrete, nameable process that takes more than a few lines and/or that we think might change
* If your function is longer than 20 lines, it almost certainly should be split up
* Usually functions shouldn't print unless that's **essential** to their job
* Usually functions shouldn't handle user input unless that's **essential** to their job
* Using a function is also known as **calling** a function or **invoking** a function
* remember that when a `return` statement executes, the function immediately stops and returns the result to whichever code called the function

## Basic function
```python
def function_name():
    print("This is body")
    print("This is body")
print("This is not part of the function because it's outdented")
```

## Basic function with parameters
```python
def function_name(arga, argb, argc):
    # inside the function we can use arga (and his friends)
    # like variables because they ARE variables!
    print("This is body")
    print("This is body")
print("This is not part of the function because it's outdented")
```
