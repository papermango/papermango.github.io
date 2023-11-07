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

I came across cyclic tag systems from a Code Golf StackExchange challenge to make the smallest Turing-complete interpreter possible. One user [implemented a cyclic tag system interpreter in Pip](https://codegolf.stackexchange.com/a/111469). I'm not a code golfer, but I found it interesting how simple they were as a Turing-complete system. Additionally, the implementation almost perfectly fits into a pure functional implementation, so I decided to write one up in Haskell to practice functional programming.

Like the Turing machine's tape, a cyclic tag system keeps a word of symbols 0 and 1 as its register. And analogous to the states of a Turing machine, a cyclic tag system has an ordered list of smaller words called productions.