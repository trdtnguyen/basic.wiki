# Array
Array is the most basic data structure of any programming language.

* Array is the collection of the same type data
* Access time to an array is `O(1)`.
* Search time to an array is `O(N)` where `N` is the length of the array. If an array is ordered, binary search could be used to reduce the search time to `O(logN)`.
* Sort time of an array is `O(NlogN)` where `N` is the length of the array.
* Insert an element to an sorted array take `O(N)`.
* String in `C/C++` and many other programming languages are treated as an array of `char`.
* Internally, data in an array are allocated in adjacency bytes in memory.

## ArrayList and Resizable Arrays
In modern programming language, built-in libraries support resizable array, that is, the array automatically shrink or grow as items inserted/deleted.
Some references for real implementation: [vector (c++)](https://en.cppreference.com/w/cpp/container/vector), [ArrayList (java)](https://docs.oracle.com/javase/8/docs/api/java/util/ArrayList.html), python, php.
### C/C++
In C++, ArrayList is implemented as `vector` defined in std.
```c++
#include <vector>
#include <iostream>

int main() {
  std::vector<int> v = [1, 2, 3];
  v.push_back(4);
  
  for (int e : v){
    std::cout << e << '\n';
  }
}
```

### Java
In Java there are three data type related to resizable array: List, Set, and Map.

**List**:
* Allow duplicate objects.
* Ordered
* Implementation: ArrayList, LinkedList, Vector.

**Set**:
* Unique objects
* Unordered except in some implementations (see below).
* Implementation: HashSet, LikedHashSet, TreeSet (ordered).

**Map**
* Includes key-value pairs. Key must be unique while value could be duplicated
* Implementation: HashMap, LinkedHashMap, Hashtable, TreeMap (ordered).


### Python 
Python implement resizable array as list. List could contain different type of data.

```python
list = []
list = [1, 2, 3]
list.append('a')
```

# Linked List
Linked list is the second-most basic data structure after the array.
* The basic unit of a linked list is node. A linked list is list of nodes link together.
* Access time of linked list is `O(N)`.
* Search time of linked list is `O(N)`.
* Sorting a linked list take `O(NlogN)`
* Insert/delete a node to/from linked list take `O(1)`.

One common implementation of linked list is:
```c
struct Node {
  void* data;
  Node* left;
  Node* right;
}
struct List {
  Node* head;
  Node* tail;
}
```

## Hash Tables
* A hash table is a data structure that maps **keys** to **values** for highly efficient look up.
* Hash table is commonly used in database implementation.
* Hash table could be seen as an indexing technique that divide the whole key space into smaller clusters. Each cluster represent a search key.
* Hash table is implemented as an array of `N` **buckets**. Each *bucket* contain items with the same search key (or more precisely hash key). A hash function is used to operate hash table functions such as search, insert, delete.
* **Search**: First, achieve a hashed key from item's key by using the hash function. The hashed key is the index of the bucket to look for. Next, search in the bucket (searching in the linked list) to find the desired item.
* **Insert**: Similar to searching, first the item's key is hashed to direct to the bucket. If the bucket is empty, insert the item in the bucket. Otherwise (collision) insert the item at the end of the linked list.
* **Delete**: Similar to searching, but keep track of the previous item for easier removing task.
* Ideally,  is implemented as a linked list.