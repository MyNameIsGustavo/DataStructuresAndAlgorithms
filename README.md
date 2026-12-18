# Data Structures and Algorithms

Implementations of classic **data structures and algorithms in the C language**, organized by topic.

If you are new here: data structures are ways of organizing data in memory so that it can be stored, searched and modified efficiently, and algorithms are the step-by-step procedures that operate on that data. This repository shows practical examples of lists, stacks, queues, hash tables and binary trees, along with searching and sorting algorithms.

## Contents

### Hash Tables
Hash tables (hash maps) store values associated with keys. The folder includes a hash table implementation and a version that handles collisions with linked lists in each bucket.

### Linear Lists
- **Contiguous Lists:** elements stored sequentially in a single block of memory. Examples include product lists, separating odd and even numbers and summing numbers.
- **Linked Lists:** elements stored in nodes, each pointing to the next one. Examples include adding numbers, storing information, product lists and separating odd and even numbers.
- **Queue:** first in, first out (FIFO) structure, with insertion at the end and removal at the beginning. Includes an example combining a queue and a stack.
- **Stack:** last in, first out (LIFO) structure, with insertion and removal at the top. Includes examples with cards, expressions and signals.

### Searching
- **Linear Search:** checks each element until the target is found.
- **Binary Search:** efficient search on sorted data that repeatedly halves the search range.

### Sorting
- **Stable sorts:** bubble sort and insertion sort, which keep the relative order of equal elements.
- **Unstable sorts:** selection sort, which does not guarantee the relative order of equal elements.

### Trees
- **Binary Trees:** insertion and linking of nodes, traversals (in-order, pre-order, post-order and level order), removal, tree functions such as height, comparison of trees and a binary tree that stores text.

## Repository structure

\`\`\`text
.
├── Hash Tables/
├── Linears Lists/
│   ├── Contiguous Lists/
│   ├── Linked Lists/
│   ├── Queue/
│   └── Stack/
├── Searching/
├── Sorting/
│   ├── Stable Sort/
│   └── Unstable Sort/
├── Trees/
│   └── Binary Trees/
├── LICENSE
└── README.md
\`\`\`

## How to run

Each file is an independent C program. Compile and run any of them with GCC:

\`\`\`bash
git clone https://github.com/MyNameIsGustavo/DataStructuresAndAlgorithms.git
cd DataStructuresAndAlgorithms

gcc "Sorting/Stable Sort/Exercises-BubbleSort.c" -o bubble
./bubble
\`\`\`

## License

See the [LICENSE](LICENSE) file.
