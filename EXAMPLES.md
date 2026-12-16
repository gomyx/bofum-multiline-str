# bofum-multiline-str examples

Worked examples for bofum-multiline-str: each one shows a small input with a multiline str problem and the exact report it produces.

## Example 1

```
$ bofum-multiline-str sample1.txt
bofum-multiline-str: table 1: ok (multiline str)
```

Exit status: 0.

## Example 2

```
$ bofum-multiline-str sample2.txt
bofum-multiline-str: table 2: fix (multiline str)
```

Exit status: 1.

## Example 3

```
$ bofum-multiline-str sample3.txt
bofum-multiline-str: table 3: warn (multiline str)
```

Exit status: 1.

