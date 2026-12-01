lean unikernel hello world

Lean is an open-source programming language and proof assistant that
enables correct, maintainable, and formally verified code

__using lake__

```
    lake new hello_lean
    lake build
    ops run .lake/build/bin/hello_lean
```

__using lean__

```
lean --c=Hello.c Hello.lean
leanc -o Hello Hello.c
ops run Hello
```
