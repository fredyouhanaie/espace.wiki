# Welcome to the espace wiki!

## Introduction

`espace` is an Erlang implementation of the Tuple Spaces (or Linda)
paradigm. Details can be found on Wikipedia for
[Linda](https://en.wikipedia.org/wiki/Linda_(coordination_language))
and [Tuple Spaces](https://en.wikipedia.org/wiki/Tuple_space).

Another good source that describes the paradigm well is the following
paper:

> Carriero, Nicholas & Gelernter, David. (1989).
> How to Write Parallel Programs: A Guide to the Perplexed.
> ACM Computing Surveys. 21. 323-357.

The basic idea behind tuple spaces is that an application is given a
storage pool where tuples are added to via the `out` operation, or
taken from the pool via the `in` or `rd` operations.

There are also many concurrently active worker processes that look for
tuples that match certain patterns, or they block until such a tuple
is added to the pool, probably by another worker via the `out`
operation.

The worker processes are started via the `eval` operation. A worker
can in turn start further workers via the `eval` operation.
