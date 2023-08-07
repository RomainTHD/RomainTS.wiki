Rearrange code (static, then private, then public, etc)

---

Re-enable husky

---

Run testsuite inside TypeScript instead of Python

testsuite: either use https://github.com/microsoft/dts-gen or `tsc -d --declarationDir dist/lib --declarationMap --emitDeclarationOnly`

---

Check https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators

---

Make types immutable

```ts
const x = 1;
x %= 2;
```

---

Lexical declaration cannot appear in a single-statement context

```ts
if (condition)
  let i = 0;
```
