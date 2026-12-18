# c-maths

Solutions to math and algorithm problems in C, written while working through a
seminar course on C programming.

Each folder is one seminar; each file is one problem.

| Folder | Topics |
| --- | --- |
| `01-seminar` | Integer arithmetic: Euclidean modulo, greatest common divisor |
| `02-seminar` | Prime numbers with the sieve of Eratosthenes, area of a triangle by coordinates |
| `03-seminar` | Arrays: insertion sort, linear search, min and max, Fisher-Yates shuffle |
| `04-seminar` | Linked lists: reading numbers from a file and reordering even and odd ones |

## Build and run

Any C compiler works:

```sh
cc -std=c11 -Wall -o problem 02-seminar/problem-gf.c
./problem
```

Some programs read their input from stdin or from a file next to them
(for example `04-seminar/input.txt`).

## License

[MIT](LICENSE)
