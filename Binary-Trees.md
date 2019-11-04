- made of nodes
- a tree is a D.A.G (directed async graph)

### Types of Trees

- Balanced binary Tree: Right side and Left side does not vary by more than height of 1. 
- Not Balanced search tree: Right side and Left side _DOES_ varies by more than height of 1. 
- Complete tree aka heaps: MUST be loaded from left to right. Also balanced.
- Perfect tree: complete, balanced, and full. All spots taken. 

- Binary Search Tree
  - Anything _less_ than superroot.value must go to the left.
  - Anything _greater_ than supperroot.value must go to the right.
  - the furthest left must be less than superroot
  - Time: O(log2 n)
  - Space: O(1) if using while loop.
or O(depth) if using recursion. Not instantiating new memory. 

- Binary Tree
  - Time: O(n)
  - Space for depth first traversal: O(depth) if using recursion. 
  - Use stacks of traversing without recursion.

### Pseudo Code

    preorder check
   if (root.left) {
    preorder()
   }
    inorder check
   if (root.right){
     preorder()
   } 
    postorder check

### Code

```js

//Build class
class BinaryTree {
  constructor(root = null) {
  this.root = root;
  }

preOrder() {
  let results = [];
  let _walk = (node) => {
    results.push(node.value);
    if(node.left) {
      _walk(node.left);
    }
    if (node.left) {
      _walk(node.left);
    } 
  }
 }
 
 inOrder() {
   let results = [];
   let _walk = (node) => {   
   if (node.left){
     _walk(node.left));
   }

 }
}

//Node Class
class Node {
  constructor(value, left = null, right = null){
  this.value = value;
  this.right = right;
  this.left  = left;
  }
}

```

### Breadth first traversal

- Use an array
- Use a queue (always enqueue Left first), go by levels
 1. enqueue our superroot 
 2. dequeue our superroot
 3. enqueue superroot Left child
 4. enqueue supperroot right child

- Time: O(n) because go through all levels
- Space: O(w) --> w: width of tree
