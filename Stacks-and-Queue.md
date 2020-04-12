Stack and Queue are data structures commonly used to support in memory operations such as graph travel, text processing.

# Stack
* First-in-last-out (FILO) fashion.
* Primary functions: `push(item)`, `pop()`, `peek()`, 'isEmpty()`.
* Searching takes O(N) while insert/delete take O(1)

```java
public class MyStack<T> {
  private static class StackNode<T> {
    private T data;
    private StackNode<T> next;

    public StackNode(T data) {
      this.data = data;
    }
  }

  private StackNode<T> top;

  public T pop() {
    if (top == null) throw new EmptyStackException();
    T item = top.data;
    top = top.next;
    return item;
  }

  public void push(T item) {
    StackNode<T> t = new StackNode<T>(item);
    t.next = top;
    top = t;
  }

  public T peek() {
    if (top == null) throw new EmptyStackException();
    return top.data;
  }

  public boolean isEmpty() {
    return top == null;
  }
}

```

# Queue
* First-in-first-out (FIFO) fashion.
* Common usages: Breadth-first search, cache
* Support functions: `add(item)`, `remove()`, `peek()`, and `isEmpty()`

```java
public class MyQueue<T> {
  private static class QueueNode<T> {
    private T data;
    private QueueNode<T> next;

    public QueueNode(T data){
      this.data = data;
    }
  }

  private QueueNode<T> first;
  private QueueNode<T> last;

  /*Add an item into last*/
  public void add(T item) {
    QueueNode<T> node = new QueueNode<T>(item);
    if (last != null){
      last.next = t;
    }
    last = t;
    if (first == null) {
      first = last;
    }
  }

  public T remove() {
    if (first == null) throw new NoSuchElementException();
    T data = first.data;
    first = first.next;
    if (first == null) {
      last = null;
    }
    return data;
  }

  public T peek() {
    if (first == null) throw new NoSuchElementException();
    return first.data;
  }

  public boolean isEmpty() {
    return first == null;
  }
} //end class
```