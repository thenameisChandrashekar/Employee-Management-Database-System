# Employee Management Database System

A command-line program in C that stores employee records in a linked list and saves them to a file.

![Employee list with sample data](docs/employee-list.png)

## Features

- **Create** a record with a name, employee ID and salary
- **Display** all records in a table
- **Modify** any field of a record
- **Delete** a record
- **Save** to a file when you quit, and load it again at the next start

## Design

Each record is a node in a singly linked list, so there is no fixed limit on how many it can hold.

```mermaid
flowchart LR
    F[(recorddatabase.dat)] -->|load at start| L[Linked list in memory]
    M[Menu] --> L
    L -->|save on quit| F
```

| Function | Job |
|---|---|
| `addNewrecord()` | Adds a node at the end of the list |
| `listAll()` | Walks the list and prints each record |
| `modifyrecord()` | Finds a record by number and updates it |
| `deleterecord()` | Finds a record by number and removes it |
| `findnum()` | Finds a record by number |

## Tech stack

C, GCC, Code::Blocks

## Run it

```bash
gcc code.c -o employees
./employees
```

It was written on Windows with Code::Blocks. It uses the old `gets()` function, so newer compilers may show a warning or need an older C standard, such as `-std=gnu89`.
