Rearrange code (static, then private, then public, etc)

Re-enable husky

Run testsuite inside TypeScript instead of Python

Check https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators

Make types immutable!

Handle type literals, like `let x: false = false;`

```ts
const x = 1;
x %= 2;
```

testsuite: either use https://github.com/microsoft/dts-gen or `tsc -d --declarationDir dist/lib --declarationMap --emitDeclarationOnly`