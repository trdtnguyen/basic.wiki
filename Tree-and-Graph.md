# Tree Basic
Tree is the common data structure used in algorithms and code interview. This section describes some basics about tree data structure.

## Definition
A tree is a data structure consists of nodes.
* Root node is the node has no parent, zero or more child nodes.
* Each child node has zero or more child nodes. Nodes have zero child nodes is leaf nodes.

## Simple implementation
```c++
public class Node {
  void* data;
  public Node[] children;
}

public class Tree {
  public Node root;
}
```

## Binary Tree
**Binary Tree**: A binary tree is a tree which each node has up to two children.
The Node class for binary tree could be specified as:
```c++
public class Node {
  void* data;
  public Node left;
  public Node right;
}
```

**Binary Search Tree (BST)**: A BST is a binary tree which each node follow the specific **ordering** property (descendants, increase).

**Balanced vs. Unbalanced**: A balanced tree is a tree which each node has its children's height differences up to one level. Two common balanced trees are red-black tree and AVL tree.

**Complete Binary Tree**: A complete binary tree is a binary tree that every level of the tree is fully filled, except for the last level.

**Full Binary Tree**: A full binary tree is a binary tree which every node has either zero or two children. In the other words, a full binary tree is a binary tree which nodes have even number of children (0 or 2).
 
**Perfect Binary Tree** A perfect binary tree is a binary tree that is both full and complete.

## Binary Tree Traversal
**In-Order Traversal**
```c++
void inOrderTraversal( TreeNode node){
  if (node != NULL){
    inOrderTraversal(node.left);
    visit(node);
    inOrderTraversal(node.right);
  }
}
```
**Pre-order Traversal**
```c++
void preOrderTraversal( TreeNode node){
  if (node != NULL){
    visit(node);
    preOrderTraversal(node.left);
    preOrderTraversal(node.right);
  }
}
```
**Post-Order Traversal**
```c++
void postOrderTraversal( TreeNode node){
  if (node != NULL){
    postOrderTraversal(node.left);
    postOrderTraversal(node.right);
    visit(node);
  }
}
```
## Binary Heaps (Min-Heaps and Max-Heaps)
Min heap is a [complete binary tree](#binary-tree) which node is smaller than its children.
Max heap is defined similar to min heap but reverse order.
Min heap has two main functions: insert and extractMin

**Insert:** insert from the most right bottom node than swap with the parent until the min-heap properties satisfied.

**ExtractMin:** Search the min value is easy (i.e., the root) but how to remove the min value?

Step 1: Remove the root.

Step 2: Swap the root with the last element in the heap (the bottomost righmost element). Then we swap down this element with right or left child until the min-heap propertites are satisfied.

## Tries (Prefix Trees)
A trie is a variant of a n-ary tree in which characters are stored at each node. Each path down the tree may represent a word.
The * nodes (null nodes) are marked as a complete word.
A best used of trie is showing all possible prefix lookups in O(K) time, where K is the length of the string.

# Graphs
A tree is a connected graph without cycles.

A graph is simply a collection of nodes with edges between them.

Graph can be either directed or undirected.

**Connected graph**: is a graph which there is a path between every pair of vertices.

**Acyclic graph**: is a graph without cycles

## Representing graph
### Adjacency List
The most common representation of graph. Each node contains list of its adjacency nodes. A simple implementation of adjacency list is:
```c++
class Node {
  public void* data;
  public Node[] children;
}
class Graph {
  public Node[] nodes;
}
```
Graph data could be store in text file as:
```
0: 1
1: 2
2: 0, 3
3: 2
4: 6
5: 4
6: 5
```
### Adjacency Matrix
An adjacency matrix is an NxN boolean matrix, where N is the number of nodes. A `true` value of `matrix[i][j]` indicates there is an edge between vertex `i` and vertex `j`.

## Graph Search
The most two common way to search a graph is depth-first search and bread-first search.

**Depth-First Search (DFS)**
```c++
void dfsSearch(Node root) {
  if (root == null) return;
  visit(root);
  root.visisted = true;
  for each Node n in root.adjacent){
    if (!n.visited) dfsSearch(n);
  }
}
```
**Breadth-First Search (DFS)**
```c++
void bfsSearch(Node root){
  Queue queue = new Queue();
  root.visited = true;
  queue.enqueue(root);
  
  while (!queue.isEmpty()){
    Node n = queue.dequeue();
    visit(n);
    for each node m in n.adjacent {
       if (!m.visited) {
          m.visited = true;
          queue.enqueue(m);
       }
    }
  }
}
```