---
title: "CLI in Haskell: user-input cyclic tag systems"
date: 2023-11-24T12:01:51-06:00
draft: true
summary: "In which I attempt to explain applicatives"

categories:
- Experiments

tags:
- Haskell
- Math
---

{{< alert "lightbulb" >}}
This is a follow up to my [last blog post](../cyclictagsystems). If you don't know what a cyclic tag system is or would like to understand how the code simulating it works, give it a read!
{{< /alert >}}

{{< katex >}}

## The problem

In my last post, I'd made a cyclic tag system simulator in Haskell, which I'll be calling Cyts for now. To make Cyts useful, it'd need to be able to take user input and do a few other nice things. So the next step was to build a CLI for Cyts that can read in a cyclic tag simulator from the user somehow and have a few nice options to boot. I'd want Cyts to:

- Have default short output and optional verbose output, so it doesn't always print the full machine output
- Specify number of steps
- Find repeated states, identifying standard halt mechanics
- Accept user input for custom systems, including empty productions
  - Take user input from stdin and file input, and allow multiple types of input or no input

Unfortunately, Haskell is known to be particularly troublesome with "side effects" and usually dislikes taking input from outside the program. However, with use of the `IO` and `Maybe` monads and the applicative parsing interface that the [`optparse-applicative`](https://hackage.haskell.org/package/optparse-applicative) library provides, implementing these turns out to require relatively little code.

## Applicatives and `optparse-applicative`

Most of the work was spent in learning how to use `optparse-applicative,` since it handles pretty much everything else. While it's built to be very approachable and doesn't require a knowledge of applicatives to use, it helps to know applicatives to understand what's going on. Applicatives are a step above functors, so it helps to cover functors.

First, some math. Functors come from category theory. Category theory studies math at a birds-eye level, abstracting above any one field. In category theory, **categories** are collections of objects with arrows or morphisms between them. Objects represent any mathematical object, and morphisms For example, the category **Grp** has all groups as its objects and group homomorphisms as its morphisms. **Grp** contains all of classical group theory, and a category theorist studies categories like **Grp** from the "outside" instead of using group theory to study the "inside." What functors are, then, are maps between categories that *preserve morphisms*. That means if there was a morphism between two objects A and B in one category, there's a morphism going the same direction between the objects that A and B got mapped to in the other category. So what does this mean for programmers?

In Haskell, functors are essentially typeclasses that have the same properties as their mathematical counterparts. Recall Haskell typeclasses are analogous to Java interfaces, in that they specify functions that a type must implement.  