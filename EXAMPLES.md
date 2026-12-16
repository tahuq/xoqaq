# xoqaq examples

Worked examples for xoqaq: each one shows a small input with a jti replay problem and the exact report it produces.

## Example 1

```
$ xoqaq sample1.txt
xoqaq: token 1: warn (jti replay)
```

Exit status: 1.

## Example 2

```
$ xoqaq sample2.txt
xoqaq: token 2: warn (jti replay)
```

Exit status: 1.

## Example 3

```
$ xoqaq sample3.txt
xoqaq: token 3: ok (jti replay)
```

Exit status: 0.

