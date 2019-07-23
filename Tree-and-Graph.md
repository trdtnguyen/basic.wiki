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

## Binary Tree
**Binary Tree**: A binary tree is a tree which each node has up to two children.

**Binary Search Tree (BST)**: A BST is a binary tree which each node follow the specific **ordering** property (descendants, increase).

**Balanced vs. Unbalanced**: A balanced tree is a tree which each node has its children's height differences up to one level. Two common balanced trees are red-black tree and AVL tree.

**Complete Binary Tree**: A complete binary tree is a binary tree that every level of the tree is fully filled, except for the last level.

**Full Binary Tree**: A full binary tree is a binary tree which every node has either zero or two children. In the other words, a full binary tree is a binary tree which nodes have even number of children (0 or 2).
 
**Perfect Binary Tree** A perfect binary tree is a binary tree that is both full and complete.

## Binary Tree Traversal
**In-Order Traversal**
```
void inOrderTraversal( TreeNode node){
  if (node != NULL){
    inOrderTraversal(node.left);
    visit(node);
    inOrderTraversal(node.right);
  }
}
```
**Pre-order Traversal**
```
void preOrderTraversal( TreeNode node){
  if (node != NULL){
    visit(node);
    preOrderTraversal(node.left);
    preOrderTraversal(node.right);
  }
}
```
**Post-Order Traversal**
```
void postOrderTraversal( TreeNode node){
  if (node != NULL){
    postOrderTraversal(node.left);
    postOrderTraversal(node.right);
    visit(node);
  }
}
```
## Binary Heaps (Min-Heaps and Max-Heaps)
