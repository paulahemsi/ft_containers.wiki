[From Wikipedia](https://en.wikipedia.org/wiki/Red%E2%80%93black_tree)

In computer science, a red–black tree is a kind of [self-balancing binary search tree](https://en.wikipedia.org/wiki/Self-balancing_binary_search_tree). Each node stores an extra bit representing "color" ("red" or "black"), used to ensure that the tree remains balanced during insertions and deletions

When the tree is modified, the new tree is rearranged and "repainted" to restore the coloring properties that constrain how unbalanced the tree can become in the worst case. The properties are designed such that this rearranging and recoloring can be performed efficiently.

The `black depth` of a node is defined as the number of black nodes **from the root to that node** (i.e. the number of black ancestors). The `black height` of a red–black tree is the number of black nodes **in any path from the root to the leaves**, which, by requirement 4, is **constant** (alternatively, it could be defined as the black depth of any leaf node).

In addition to the **requirements** imposed on a binary search tree the following **must be satisfied** by a red–black tree:

* Each node is either red or black.
* All NIL nodes (figure 1) are considered black.
* A red node does not have a red child.
* Every path from a given node to any of its descendant NIL nodes goes through the same number of black nodes.

The `read-only operations`, such as search or tree traversal, **do not** affect any of the requirements. On the other hand, the `modifying operations` **insert** and **delete** easily maintain requirements 1 and 2, but with respect to the other requirements some *extra effort has to be taken*, in order to avoid the introduction of a violation of requirement 3, called a `red-violation`, or of requirement 4, called a `black-violation`.

The requirements enforce a critical property of red–black trees: **the path from the root to the farthest leaf is no more than twice as long as the path from the root to the nearest leaf**. The result is that the tree is `height-balanced`. Since operations such as `inserting`, `deleting`, and `finding` values require worst-case time proportional to the height of the tree, this upper bound on the height allows red–black trees to be efficient in the worst case, namely logarithmic in the number n of entries, which is not the case for ordinary binary search trees.

[Red-black three visualization](https://www.cs.usfca.edu/~galles/visualization/RedBlack.html)

![red-black-tree](https://user-images.githubusercontent.com/63563271/156001637-d9b2a4da-0431-44f7-be29-a4ad14a7c5b7.gif)

## Sentinel_node

In order to save a marginal amount of execution time, these (possibly many) NIL leaves may be implemented as pointers to one unique (and black) sentinel node

The globally available pointer sentinel to the single deliberately prepared data structure Sentinel = *sentinel is used to indicate the absence of a child, instead of lots of null pointers

```cpp
// global variable
bst_node Sentinel, *sentinel = &Sentinel;
// global initialization
Sentinel.child[0] = Sentinel.child[1] = sentinel;

BST->root = sentinel;                 // before the first insertion (not shown)
```

Note that the pointer sentinel has always to represent every leaf of the tree. This has to be maintained by the insert and delete functions. It is, however, about the same effort as when using a NULL pointer.

```cpp
struct bst_node *SearchWithSentinelnode(struct bst *bst, int search_key) {
    struct bst_node *node;
    // Prepare the “node” Sentinel for the search:
    sentinel->key = search_key;
 
    for (node = bst->root;;) {
        if (search_key == node->key)
            break;
        if search_key < node->key:
            node = node->child[0];    // go left
        else
            node = node->child[1];    // go right
    }
 
    // Post-processing:
    if (node != sentinel)
        return node;                  // found
    // search_key is not contained in the tree:
    return NULL;
}
```

* With the use of SearchWithSentinelnode searching loses the R/O property. This means that in applications with concurrency it has to be protected by a mutex, an effort which normally exceeds the savings of the sentinel.
* SearchWithSentinelnode does not support the tolerance of duplicates.
* There has to be exactly one “node” to be used as sentinel, but there may be extremely many pointers to it.