# dict
See [[hash map]] for a general discussion of this data structure
## Making a dict
```python
d = {}
```

## Putting a key-value pair in dict
```python
d[key] = value
```

## Looking up a value given a key
```python
value = d[key]
```


## Updating a key's value
```python
d[key] += 1
```

## Looping through dictionary
```
for k,v in d.items():
    print(k,v)
```


## Example program using a dictionary
This function finds the most commonly occurring word in the string doc
```python
def most_freq_word(doc):
    import string
    doc = doc.translate(string.maketrans("",""), string.punctuation)
    # above line is magic spell to remove punctuation.
    words = doc.split() # a list of all of the words
    freqs = {}
    for word in words:
        if word in freqs:
            freqs[word] += 1 # update the value
        else:
            freqs[word] = 1
    most_freq = 0
    most_freq_word = None
    for word, freq in freqs:
        if freq > most_freq:
            most_freq_word = word
            most_freq = freq
    return most_freq_word
```
