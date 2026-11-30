What are the core differences between type aliases and interface in TypeScript? When should we choose one over the other?

Answer:

## Introduction
TypeScript has three special types are confusing sometimes: 'any', 'unknown', and 'never'.  Understanding them helps us write code that fails early instead of crashing during runtime

## Detailed Body

'any' means using javascript, no type check. asking typescript to ignore this type literally. A value typed as it can be assigned anywhere, and we can call any property on it without complaints from the compiler. That feels convenient, but doesn't serve the purpose

example:
let data: any = "hello";
data.toFixed(2); // crashes at runtime


'unknown' is the safe top type. Almost anything can be assigned to 'unknown', but we cannot use the value until we narrow it

example:
function printInput(input: unknown): void {
  if (typeof input === "string") {
    console.log(input.length);
  }
}


'never' is the bottom type. it is at the bottom of the hierarchy


function failMessage(message: string): never {
  throw new Error(message);
}


In the hierarchy, every type is assignable to 'unknown' and 'any', but 'never' is not assignable to every type. But can use 'unknown' over 'any' because 'unknown' keeps type safety until we prove what the value is

## Conclusion

we shouldn't use 'any' unless we truly have no better option, and use 'never' for impossible outcomes
