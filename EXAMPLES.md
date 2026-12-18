# pexok examples

Worked examples for pexok: each one shows a small input with a rate audit problem and the exact report it produces.

## Example 1

```
$ pexok sample1.txt
pexok: request 1: ok (rate audit)
```

Exit status: 0.

## Example 2

```
$ pexok sample2.txt
pexok: request 2: warn (rate audit)
```

Exit status: 1.

## Example 3

```
$ pexok sample3.txt
pexok: request 3: fix (rate audit)
```

Exit status: 1.

