What are the core differences between type aliases and interface in TypeScript? When should us choose one over the other?

## Introduction

 'type' aliases and 'interface' look similar at first, but they behave differently. Knowing those differences helps us pick the right one

## Detailed Body

An interface describes the structure of an object. A type alias can also describe an object, but it can also name unions, tuples

example:
interface User {
  id: number;
  name: string;
}

type UserId = string | number;
type Point = [number, number];


Interfaces support declaration merging. If we declare the same interface twice, typeScript merges the properties into one

example:
interface Product {
  title: string;
}

interface Product {
  price: number;
}
// now Product now has both title and price


Both support extension, but the style differs. Interfaces use 'extends'. Types usually use intersection ('&').

example:
interface Admin extends User {
  role: "admin";
}

type Moderator = User & { role: "moderator" };


Choose 'interface' when we are modeling object shapes, especially public APIs that may grow over time. 
Prefer 'type' when we need unions or computed types

## Conclusion

Interfaces is for extendable object contracts. Type aliases are for advanced type compositions.
