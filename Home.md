**Welcome to the Codes-repo wiki**`


Q1)Develop a Contact Management System that efficiently stores and manages a large number of contacts. The system should provide functionalities for adding, deleting, searching, and displaying contacts. The contacts should be stored in a balanced manner to optimize performance. The system should store contact information such as phone number, name, and email. Users should be able to add contacts, delete contacts by phone number, search for contacts by phone number, and display all contacts in sorted order based on phone numbers.
Code:-
`#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct Contact {
    char phoneNumber[15];
    char name[50];
    char email[50];
};

struct AVLNode {
    struct Contact contact;
    struct AVLNode* left;
    struct AVLNode* right;
    int height;
};

int max(int a, int b) {
    return (a > b) ? a : b;
}

int getHeight(struct AVLNode* node) {
    if (node == NULL)
        return 0;
    return node->height;
}

struct AVLNode* createNode(struct Contact contact) {
    struct AVLNode* node = (struct AVLNode*)malloc(sizeof(struct AVLNode));
    node->contact = contact;
    node->left = NULL;
    node->right = NULL;
    node->height = 1;
    return node;
}

struct AVLNode* rightRotate(struct AVLNode* y) {
    struct AVLNode* x = y->left;
    struct AVLNode* T2 = x->right;

    x->right = y;
    y->left = T2;

    y->height = max(getHeight(y->left), getHeight(y->right)) + 1;
    x->height = max(getHeight(x->left), getHeight(x->right)) + 1;

    return x;
}

struct AVLNode* leftRotate(struct AVLNode* x) {
    struct AVLNode* y = x->right;
    struct AVLNode* T2 = y->left;

    y->left = x;
    x->right = T2;

    x->height = max(getHeight(x->left), getHeight(x->right)) + 1;
    y->height = max(getHeight(y->left), getHeight(y->right)) + 1;

    return y;
}

int getBalanceFactor(struct AVLNode* node) {
    if (node == NULL)
        return 0;
    return getHeight(node->left) - getHeight(node->right);
}

struct AVLNode* insertContact(struct AVLNode* node, struct Contact contact) {
    if (node == NULL)
        return createNode(contact);

    int cmp = strcmp(contact.phoneNumber, node->contact.phoneNumber);

    if (cmp < 0)
        node->left = insertContact(node->left, contact);
    else if (cmp > 0)
        node->right = insertContact(node->right, contact);
    else
        return node;

    node->height = 1 + max(getHeight(node->left), getHeight(node->right));

    int balanceFactor = getBalanceFactor(node);

    if (balanceFactor > 1 && strcmp(contact.phoneNumber, node->left->contact.phoneNumber) < 0)
        return rightRotate(node);

    if (balanceFactor < -1 && strcmp(contact.phoneNumber, node->right->contact.phoneNumber) > 0)
        return leftRotate(node);

    if (balanceFactor > 1 && strcmp(contact.phoneNumber, node->left->contact.phoneNumber) > 0) {
        node->left = leftRotate(node->left);
        return rightRotate(node);
    }

    if (balanceFactor < -1 && strcmp(contact.phoneNumber, node->right->contact.phoneNumber) < 0) {
        node->right = rightRotate(node->right);
        return leftRotate(node);
    }

    return node;
}

void inorderTraversal(struct AVLNode* root) {
    if (root != NULL) {
        inorderTraversal(root->left);
        printf("Phone Number: %s, Name: %s, Email: %s\n", root->contact.phoneNumber, root->contact.name, root->contact.email);
        inorderTraversal(root->right);
    }
}

void freeAVLTree(struct AVLNode* node) {
    if (node != NULL) {
        freeAVLTree(node->left);
        freeAVLTree(node->right);
        free(node);
    }
}

int main() {
    struct AVLNode* root = NULL;
    struct Contact contact;
    char choice;

    do {
        printf("Enter the phone number: ");
        scanf("%s", contact.phoneNumber);
        printf("Enter the name: ");
        scanf("%s", contact.name);
        printf("Enter the email: ");
        scanf("%s", contact.email);

        root = insertContact(root, contact);

        printf("Do you want to add another contact? (y/n): ");
        scanf(" %c", &choice);
    } while (choice == 'y' || choice == 'Y');

    printf("\nContacts in the AVL tree:\n");
    inorderTraversal(root);

    freeAVLTree(root); return 0; }`




Q2)Write a program in C to implement a binary tree and perform a real-time pre-order traversal on the tree.
`#include <stdio.h>
#include <stdlib.h>

struct Node {
    int data;
    struct Node* left;
    struct Node* right;
};

struct Node* createNode(int data) {
    struct Node* newNode = (struct Node*)malloc(sizeof(struct Node));
    newNode->data = data;
    newNode->left = NULL;
    newNode->right = NULL;
    return newNode;
}

void preOrderTraversal(struct Node* root) {
    if (root == NULL)
        return;

    printf("%d ", root->data);
    preOrderTraversal(root->left);
    preOrderTraversal(root->right);
}

struct Node* buildTree() {
    struct Node* root = NULL;
    int data;
    char choice;

    do {
        printf("Enter data for a node: ");
        scanf("%d", &data);

        struct Node* newNode = createNode(data);

        if (root == NULL)
            root = newNode;
        else {
            struct Node* current = root;
            struct Node* parent;
            while (1) {
                parent = current;

                if (data < parent->data) {
                    current = current->left;

                    if (current == NULL) {
                        parent->left = newNode;
                        break;
                    }
                } else {
                    current = current->right;

                    if (current == NULL) {
                        parent->right = newNode;
                        break;
                    }
                }
            }
        }

        printf("Do you want to add more nodes? (y/n): ");
        scanf(" %c", &choice);
    } while (choice == 'y' || choice == 'Y');

    return root;
}

int main() {
    printf("Build a Binary Tree\n");
    struct Node* root = buildTree();

    printf("\nReal-time Pre-order Traversal:\n");
    preOrderTraversal(root);

    return 0;
}
`
