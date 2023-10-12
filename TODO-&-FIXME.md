Rearrange code (static, then private, then public, etc)

---

Re-enable husky

---

Run testsuite inside TypeScript instead of Python

testsuite: either use https://github.com/microsoft/dts-gen or `tsc -d --declarationDir dist/lib --declarationMap --emitDeclarationOnly`

---

Check https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference

---

`Array.prototype.map` isn't correctly typed as of right now

---

Check variables are initialized before use

---

Infer function args

```ts
let f: (e: number) => number = (e) => e;
```

---

```ts
let f: <T> (x: T | undefined) => void; // <-- this will raise an assertion error
```
