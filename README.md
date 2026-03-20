# 📄 get_next_line

A C function that reads a file descriptor line by line, developed as part of the 42 curriculum.

## 📖 About

`get_next_line` is a core project of the 42 curriculum. The goal of this project is to implement a function that reads and returns one line at a time from a file descriptor, including the newline character when present.

## 🧩 What’s Included

This project includes:

- reading from a file descriptor line by line
- handling buffered reads with a defined `BUFFER_SIZE`
- storing leftover data between function calls
- managing dynamic memory correctly

## 🗂️ Project Structure

```text
get_next_line/
├── README.md
├── .gitignore
├── inc/
│   └── get_next_line.h
└── src/
    ├── get_next_line.c
    └── get_next_line_utils.c
```

## 🚀 Usage

Clone the repository and move into the project folder:

```bash
git clone https://github.com/bde-luce/get_next_line.git
cd get_next_line
```

To use the function in another project, include the header file:

```c
#include "get_next_line.h"
```

Then compile your program with the project files:

```bash
cc main.c src/get_next_line.c src/get_next_line_utils.c -Iinc -D BUFFER_SIZE=42 -o my_program
```

## ⚙️ Compilation Notes

When compiling this project, `BUFFER_SIZE` must be defined with `-D`.

Example:

- `-D BUFFER_SIZE=42`

You can replace `42` with any positive integer value depending on the behavior you want to test.


## 📝 Notes

This project is part of the 42 School curriculum. The repository was later reorganized for clearer structure and presentation.