Rearrange code (static, then private, then public, etc)

---

Re-enable husky

---

Run testsuite inside TypeScript instead of Python

testsuite: either use https://github.com/microsoft/dts-gen or `tsc -d --declarationDir dist/lib --declarationMap --emitDeclarationOnly`

---

Check https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators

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