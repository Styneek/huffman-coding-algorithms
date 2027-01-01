# Huffman Coding

A text file compressor in C. It builds a Huffman tree with its own priority queue (a binary min-heap), so frequent characters get shorter codes. The menu is in Polish.

**Stack:** C11, Make

## Features

- Compress a file and restore the exact original
- Priority queue written from scratch: add, remove, change priority, and build from an array
- Menu for testing the queue by hand

On the included `sample.txt`, the file shrinks from 1,911 to 804 bytes, including the code table. Very small or random files can grow, because the table is stored with the data.

<img src="docs/compression.png" alt="Compressing and restoring a file" width="560">

## Run it

```bash
git clone https://github.com/Styneek/huffman-coding-algorithms.git
cd huffman-coding-algorithms
make
./huffman
```

Choose `2` to compress or `3` to decompress, then type the input and output file names.

## Structure

- `huffman.c`: tree, codes, compression and decompression
- `priority_queue.c`: min-heap
- `main.c`: menu
