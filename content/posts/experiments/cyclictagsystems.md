---
title: "A cyclic tag system in Haskell"
date: 2023-11-02T13:20:56-05:00
draft: true

categories:
- Experiments

tags:
- Haskell
- Math
---

{{< katex >}}

I came across cyclic tag systems from a Code Golf StackExchange challenge to make the smallest Turing-complete interpreter possible. One user [implemented a cyclic tag system interpreter in Pip](https://codegolf.stackexchange.com/a/111469). I'm not a code golfer, but I found it interesting how simple they were as a Turing-complete system. Additionally, the implementation almost perfectly fits into a pure functional implementation, so I decided to write one up in Haskell to practice functional programming.

Like the Turing machine's tape, a cyclic tag system keeps a word of symbols \\(0\\) and \\(1\\) as its register. And analogous to the states of a Turing machine, a cyclic tag system has an ordered list of smaller words called productions. At each step, we look at the leftmost character of the register. If the leftmost character is \\(0\\), nothing is added. If it is \\(1\\), the current production is appended to the end of the register. In either case, the leftmost character is then removed and the current production moved to the next production in the list. If we're at the end of our list of productions, we cycle back to the beginning.

It turns out that cyclic tag systems can simulate any tag system and that tag systems are Turing-complete, so cyclic tag systems are Turing-complete. We can consider our cyclic tag system to halt if it clears the register[^1] or if it enters a repeating state. For now, I've only implemented a halt if the register clears. (There is [a way to ensure the register clears when simulating a halting Turing machine](https://cs.stackexchange.com/a/44931), but that's outside the scope of simply implemeting a cyclic tag system.)

[^1]: The register clears iff it is only zeroes. For this to happen, assuming the register does not start in a state of all zeroes, at least one production must be all zeroes - otherwise, every time a 1 is hit in the register, another 1 will be added.

## Implementation

Implementing a cyclic tag system requires two data structures: a looping list of lists for the productions, and a linked list for the register. The register should ideally have constant access to the first element and constant concatenation with other lists, which would be possible with pointers by keeping pointers to the head and tail nodes of a singly linked list. The default Haskell list is a singly linked list, so concatenation is \\(O(n)\\)[^2]; there are difference lists, which provide \\(O(1)\\) concatenation but [non-constant head access](https://cstheory.stackexchange.com/a/2442).

[^2]: Repeated left-associative concatenation is \\(O(n^2)\\) in Haskell lists because the append operation `++` loops through the left list.