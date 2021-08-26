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