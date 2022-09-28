# hash map
* One of the most useful data structures
* makes it easy to quickly look up a key and obtain information (the value) associated with it
* in a real-life, human-word dictionary, the word would be the key and the dictionary entry (pronunciation, hyphenation, definition, etymology, etc.) would be the value
* We generally assume that for practical purposes a hash map has essentially $O(1)$ cost for each operation
* caveats:
  * if we get too many collisions, things will be slow ($O(n)$ in the worst case)
  * hash tables use a lot of memory because they rely on having lots of free space to work well
  * when a hash table gets too full, it needs to be resized which is an expensive operation


## Example use case: basic database
* I need to store a list of grades for each student. 
* I want to be able to easily get all of the grades for a student.
* I will store each student's name as a key with their list of grades as a value (note I have to assume unique names for each student)


## Example use case: counting word occurrences
* I want to count the occurrences of each word in a large document.
* pseudocode:
```
words_to_counts = new HashMap()
for each word in doc:
  if words_to_counts.contains(word):
    words_to_counts[word] += 1
  else:
    words_to_counts[word] = 1
max_count = 0
freq_word = None
for word,count in words_to_counts:
    if count >= max_count:
      max_count = count
      freq_word = word
print("The most frequent word is: {freq_word}")
```

## ADT (Abstract Data Type)
* stores key-value pairs where each key has a single value
* generally speaking, we expect each key to be unchangeable
* `put(k,v) -> None`: stores the key-value pair
* `contains(k) -> bool`: returns whether or not the key is present
* `get(k) -> Value`: returns the value associated with `k`
* `delete(k) -> Value`: deletes the key-value pair and returns the value previously associated with `k`
* `size() -> int`: returns the number of key-value pairs
