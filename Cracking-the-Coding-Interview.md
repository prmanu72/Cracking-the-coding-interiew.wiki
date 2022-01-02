## Arrays and Strings
### Hash table
1. Simple implementation: array of linked lists and a hash code function
2. We can also implement the hash table with a balanced binary search tree. This gives us an O( log N)
lookup time. The advantage of this is potentially using less space, since we no longer allocate a large array. We
can also iterate through the keys in order
### ArrayList & Resizable arrays
`Arraylist<String> sentence= new Arraylist<String>(); `
1. Dynamic resizing
2. Resizing factor: 2(doubles the size of array when full)
3. Amortized insertion O(N) for N elements
### StringBuilder
```
 String joinWords(String[] words) {
 String sentence = "";
 for (String w: words) {
 sentence = sentence + w;
 }
 return sentence;
} 
```
Time complexity: O(x.n^2) [x: size of each string]

Solution: StringBuilder -  creates a resizable array of all the strings, copying them back to a string only when necessary
```
String joinWords(String[] words) {
 StringBuilder sentence new StringBuilder();
 for (String w: words) {
 sentence.append(w);
 }
 return sentence.toString();
 } 
```