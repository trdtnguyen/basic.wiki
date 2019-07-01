# Tree Basic
Tree is the common data structure used in algorithms and code interview. This section describes some basics about tree data structure.

## Definition
A tree is a data structure consists of nodes.
* Root node is the node has no parent, zero or more child nodes.
* Each child node has zero or more child nodes. Nodes have zero child nodes is leaf nodes.

## Simple implementation
```
public class Node {
void* data;
public Node[] children;
} 
public class Tree {
public Node root;
}
```