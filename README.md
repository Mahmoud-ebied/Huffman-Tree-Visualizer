# Huffman Tree Visualizer

A beginner-friendly interactive web project demonstrating **Huffman Coding**, a lossless compression technique built using a greedy algorithm.

## Features
- Enter text, including spaces and punctuation.
- Calculate character frequencies.
- Build a Huffman tree by repeatedly combining the two least-frequent nodes.
- Assign a binary code to every character.
- Visualize the tree (left edge = `0`, right edge = `1`).
- Encode the entered message.
- Compare encoded payload bits with a baseline of 8 bits per character.

## How to run
1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. Enter text and click **Build Huffman Tree**.

No installation, server, or external library is required.
# Huffman Tree Visualizer

An interactive Huffman Tree Visualizer.

## Live Demo

[Click here to open the project](https://mahmoud-ebied.github.io/Huffman-Tree-Visualizer/)
## Algorithm
1. Count each character's frequency.
2. Create a leaf node for each distinct character.
3. Repeatedly select the two nodes with the smallest frequencies.
4. Combine them into a parent whose frequency is their sum.
5. Continue until one root node remains.
6. Read each character's code from root to leaf: left is `0`, right is `1`.

## Complexity
For `n` distinct characters, this simple sorted-list implementation takes `O(n^2)` time to build the tree. Code generation is `O(n)` and encoding is `O(L)`, where `L` is the input length. A priority queue can reduce tree construction to `O(n log n)`.

## Compression-size note
The displayed comparison measures only encoded payload bits versus 8 bits per input character. It does **not** include the extra bits needed to store or transmit the frequency table/tree. It is an educational estimate, not a complete compressed-file format.

## Technologies
- HTML
- CSS
- JavaScript
