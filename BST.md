### BST
1. There must be no duplicate nodes. 
2. The right subtree of a node contains only nodes with keys greater than the node’s key.
3. The left subtree of a node contains only nodes with keys lesser than the node’s key.
4. The left and right subtree each must also be a binary search tree. 

Advantages of BST over Hash Table https://www.geeksforgeeks.org/advantages-of-bst-over-hash-table/

*  Order statistics https://www.geeksforgeeks.org/find-k-th-smallest-element-in-bst-order-statistics-in-bst/
```
// Return the Kth smallest element in the given BST 
    int KthSmallestElement(Node *root, int& k)
    {
        if(!root) return -1;
        int l = KthSmallestElement(root->left, k);
        if(l!=-1) return l;
        
        
        if(k==1) return root->data;
        k--;
        
        int r = KthSmallestElement(root->right, k);
        
        return r;
    }
```
*  Finding closest lower and greater elements https://www.geeksforgeeks.org/floor-and-ceil-from-a-bst/
*  Range queries https://www.geeksforgeeks.org/print-bst-keys-in-the-given-range/
#### Search T: O(logn)
```
struct node* search(struct node* root, int key)
{
	if (root == NULL || root->key == key)
	return root;
	
	if (root->key < key)
	return search(root->right, key);

	return search(root->left, key);
}
```
#### Insertion T: O(logn)
```
struct node {
    int key;
    struct node *left, *right;
};
struct node* newNode(int item)
{
    struct node* temp = (struct node*)malloc(sizeof(struct node));
    temp->key = item;
    temp->left = temp->right = NULL;
    return temp;
}
 
struct node* insert(struct node* node, int key)
{
    if (node == NULL)
        return newNode(key);
 
    if (key < node->key)
        node->left = insert(node->left, key);
    else if (key > node->key)
        node->right = insert(node->right, key);

    return node;
}
```

#### Deletion T: O(logn)
* Inorder successor is not always leaf node (e.g., skewed bst)
```
struct node* minValueNode(struct node* node)
{
    struct node* current = node;
 
    /* loop down to find the leftmost leaf */
    while (current && current->left != NULL)
        current = current->left;
 
    return current;
}
 
/* Given a binary search tree and a key, this function
deletes the key and returns the new root */
struct node* deleteNode(struct node* root, int key)
{
    // base case
    if (root == NULL)
        return root;
 
    if (key < root->key)
        root->left = deleteNode(root->left, key);
 
    else if (key > root->key)
        root->right = deleteNode(root->right, key);
 
    else {
        // node has no child
        if (root->left==NULL and root->right==NULL)
            return NULL;
       
        // node with only one child or no child
        else if (root->left == NULL) {
            struct node* temp = root->right;
            free(root);
            return temp;
        }
        else if (root->right == NULL) {
            struct node* temp = root->left;
            free(root);
            return temp;
        }
 
        // node with two children: Get the inorder successor
        // (smallest in the right subtree)
        struct node* temp = minValueNode(root->right);
 
        // Copy the inorder successor's content to this node
        root->key = temp->key;
 
        // Delete the inorder successor
        root->right = deleteNode(root->right, temp->key);
    }
    return root;
}
```

### AVL Tree
```
     y                               x
    / \     Right Rotation          /  \
   x   T3   - - - - - - - >        T1   y 
  / \       < - - - - - - -            / \
 T1  T2     Left Rotation            T2  T3
```

```
#include <bits/stdc++.h>

using namespace std;

struct Node{
    int val;
    int height;
    struct Node *left, *right;
};
#define node struct Node

node* newNode(int key){
    node* tmp = (node*)malloc(sizeof(node));
    tmp->val = key;
    tmp->left = tmp -> right = NULL;
    tmp->height = 1;
    return tmp;
}
```
```
int height(node *root){
    if(!root) return 0;
    return root->height;
}

int getBalance(node *root){
    return height(root->left) - height(root->right);
}
```
```
node* rightRotate(node* y){
    node* x = y->left;
    node* t2 = x->right;
    
    x->right = y;
    y->left = t2;
    
    y->height = max(height(y->left), height(y->right))+1;
    x->height = max(height(x->left), height(x->right))+1;
    
    return x;
}
node* leftRotate(node* x){
    node* y = x->right;
    node* t2 = y->left;
    
    y->left = x;
    x->right = t2;
    
    x->height = max(height(x->left), height(x->right))+1;
    y->height = max(height(y->left), height(y->right))+1;
    
    return y;
}
```
```
node* insert(node *root, int key){
    if(!root) return newNode(key);
    
    if(root->val < key){
        root->right = insert(root->right, key);
    }
    else if(key < root->val){
        root->left = insert(root->left, key);
    }
    else 
        return root;
    
    int bal = getBalance(root);
    
    //LL
    if(bal > 1 && key < root->left->val){
        return rightRotate(root);
    }
    //LR
    if(bal > 1 && key > root->left->val){
        root->left = leftRotate(root->left);
        return rightRotate(root);
    }
    
    //RR
    if(bal < -1 && key > root->right->val){
        return leftRotate(root);
    }
    //RL
    if(bal < -1 && key < root->right->val){
        root->right = rightRotate(root->right);
        return leftRotate(root);
    }
    return root;
}
```
```
void preOrder(node *root)
{
    if(root != NULL)
    {
        printf("%d ", root->val);
        preOrder(root->left);
        preOrder(root->right);
    }
}
```
```
int main()
{
    node *root = NULL;
    root = insert(root, 10);
    root = insert(root, 20);
    root = insert(root, 30);
    root = insert(root, 40);
    root = insert(root, 50);
    root = insert(root, 25);
    preOrder(root);
    return 0;
}
```