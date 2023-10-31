# Declarations

* function declaration
  * infer implicit return type
  * generic support (explicit and inferred, defaults, constraints)
* variable declaration
  * let
  * var
  * const
  * undeclared (sloppy-mode only)
* TODO: class
* enum
  * TODO: computed values: `enum E { A = 1 + 1 }`
* interface
  * inheritance support

# Statements

* conditions
* switch
* for loops
  * for / for-of / for-in
* while loops
* try / catch / finally
  * still some issues with edge-cases
* throw
* debugger
* import & export
  * types, functions, variables
  * TODO: still a lot of issues: need support for named imports, conflicts, exported namespaces / modules / interfaces, and node_modules imports
* TODO: `with`
* TODO: labels
* TODO: continue
* break
  * TODO: break label

# Expressions

* object property access
  * TODO: access property through array notation: `obj["prop"]`
  * TODO: a small subset of the standard library is available
    * some support for array generics though
* array access
* function calls
* unary operations: `void, typeof, +, -, ~, !`
  * TODO: `delete, await`
* arithmetic operations: `**, *, /, %, +, -`
* relational operations: `<, >, <=, >=`
  * TODO: `instanceof` and `in`
* equality operations: `==, !=, ===, !==`
* bitwise shift operations: `<<, >>, >>>`
* binary bitwise operations: `&, |, ^`
* TODO: binary logical operations: `&&, ||, ??`
* TODO: ternary operation
* assignments: `=, *=, /=, %=, +=, -=, <<=, >>=, >>>=, &=, ^=, |=, **=`
  * TODO: "advanced" assignments: `&&=, ||=, ??=`
  * TODO: destructuring assignment: `[a, b] = t, { a, b } = obj`
* TODO: spread operation
* TODO: comma operation
* arrow functions
* variable evaluation
  * TODO: support variable hoisting

# Literals

* arrays
* bigints
* booleans
* numbers
* `null`
* objects
* strings
* `undefined` (which isn't a literal per se, but a `globalThis` property)

# Types

* `any`
* arrays
* const literals: `const x: 0 = 0;`
* functions
* TODO: generics
* `never`
* `number`
* `object`
* objects
  * TODO: typed key: `{ [k: string]: string }`
* `string`
* type reference: `let x: Something;`
* `undefined` (again, not really a type, but anyway)
* unions
* `unknown`
* `void`

# Config

* disallow unreachable code
* disable strict mode
* TODO: no implicit any
