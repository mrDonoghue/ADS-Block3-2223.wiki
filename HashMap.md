# HashMap

```java
import java.util.*;
public class Main {
    public static void main(String[] args) {
        HashMap<String, Integer> wordFreqs = new HashMap<>();
        for (String word: args) {
            int freq = 1;
            if (wordFreqs.containsKey(word)) {
              freq = wordFreqs.get(word) + 1;
            }
            wordFreqs.put(word, freq);
        }
        String mostFreqWord = null;
        int mostFreq = 0;
        for (Map.Entry<String, Integer> kv : wordFreqs.entrySet) {
          String word = kv.getKey();
          int freq = kv.getValue();
          if (freq >= mostFreq) {
            mostFreq = freq;
            mostFreqWord = word;
          }
        }
        System.out.println("Most frequent word: " + mostFreqWord);
    }
}
```