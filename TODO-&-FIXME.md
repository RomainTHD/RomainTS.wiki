Rearrange code (static, then private, then public, etc)

---

Re-enable husky

---

Run testsuite inside TypeScript instead of Python

testsuite: either use https://github.com/microsoft/dts-gen or `tsc -d --declarationDir dist/lib --declarationMap --emitDeclarationOnly`

---

Check https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference

---

Invalid code, should be `number | void`

```ts
let maybe: any;

function f(): number | undefined {
	if (maybe) {
		return 0;
	}
}
```

---

Methods dependant on object type, e.g. `Array.prototype.map`, which isn't correctly typed as of right now

---

Check variables are initialized before use

---

Infer function args

```ts
let f: (e: number) => number = (e) => e;
```

---

```ts
let f: <T> () => T | undefined;
let x = f(); // <-- `x` is incorrectly typed as `T | undefined`
```
