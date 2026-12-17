# duvit examples

Worked examples for duvit: each one shows a small input with a trigger lint problem and the exact report it produces.

## Example 1

```
$ duvit sample1.txt
duvit: statement 1: warn (trigger lint)
```

Exit status: 1.

## Example 2

```
$ duvit sample2.txt
duvit: statement 2: warn (trigger lint)
```

Exit status: 1.

## Example 3

```
$ duvit sample3.txt
duvit: statement 3: fix (trigger lint)
```

Exit status: 1.

