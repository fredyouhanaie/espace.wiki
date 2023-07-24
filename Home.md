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

A copy of the paper can be obtained from the [ACM digital
library](https://dl.acm.org/doi/10.1145/72551.72553).

The basic idea behind tuple spaces is that an application is given a
storage pool where tuples are added to via the `out` operation, or
taken from the pool via the `in` or `rd` operations.

There are also many concurrently active worker processes that look for
tuples that match certain patterns, or they block until such a tuple
is added to the pool, probably by another worker via the `out`
operation.

The worker processes are started via the `eval` operation. A worker
can in turn start further workers via the `eval` operation.

A typical application will start with a series of `out` and `eval`
oprations. Some of the worker processes will then, using the `in` or
`rd` operations, pick the tuples added via the `out` operations,
process them, then `out` the results into the tuple space. Other
worker processes can then pick the results and process them further.

## Tuple space vs Linda

While these terms are used interchangeably in some contexts refereing
to the same thing, they are not the same.

A _tuple space_ is a data store where you insert tuples, and access
them by pattern matching. This is in contrast to other methods of data
storage and retrieval, such as key/value pairs. The Erlang Term
Storage (ETS) is an example of a tuple space, although it goes beyond
that, with features that also allow key/value type storage/retrieval,
atomic updates, etc.

_Linda_ is a specific set of operations for accessng a tuple
space. They enable creation of application where concurrent processes
communicate and coordinate via the underlying tuple space. These
operations are implemented/embedded within other languages, such as
`C-Linda` and `Fortran-Linda`.

## The current implementation

The initial implementation was carried out as part of the [Spawnfest
2017](https://spawnfest.github.io/) hackathon. So, due to the short
implementation time (48 hours) it was treated as a proof of concept,
that would be optimized over time.

The implementation has evolved well beyond the original
design. Although, most of the original ideas remain. The current
_stable_ version, the `master` branch, uses `gen_server` based servers
to handle access to the two ETS tables. The recently added
experimental version, the `exp_serverless` branch, lets all the
clients access the tables directly.

## The Mechanics of Tuple spaces (and `espace`)

The tuple space (TS) paradigm uses tuples of various shapes and sizes
as the central tool for performing computations by concurrent
actors/workers. The tuples are kept in an associative store where the
worker processes can input and output tuples as the need
arises. Worker processes can appear and disappear as the need arises.

To use a human analogy, one can imagine the tuples as post-it notes
and the associative store as a large wall. Workers can stick (`out`)
notes on the wall for others to take (`in`/`inp`/`rd`/`rdp`), who in
turn may stick other notes as needed. A worker can appear (`eval`) out
of nowhere, actually workers are created by other workers, with a note
that contains one or more expressions (a tuple), the new worker will
then evaluate the expressions replacing them with the result, and then
post the resulting note on the wall. There may be some workers that
just monitor the wall for specific patterns of tuples/notes, once they
see one, they will take the note and carry out whatever work they
should perform with it.

One last example, imagine a busy restaurant, an order from a table
arrives in the kitchen. The person who picks the order, shouts out its
contents. The chef in charge of the soup will be listening for the
soup orders and react accordingly, the one in charge of the salads
will be listening for the salad orders, etc. Once all the food is
ready, the whole order is delivered to the customer by the waiter, who
would be watching out for the complete order.

With `espace`, there are operations for outputting tuples to the TS,
operations for inputting (blocking and non-blocking) from the TS, and
operations for evaluating and outputting a tuple with
functions/expression.

Some small examples:

* add a tuple to the TS:

	> espace:out({addme, 1, 2}).

* wait for a tuple, and process it, and output the result to the TS
  (yes, the syntax is all plumbing and no porcelain!)

	  > {[X,Y], _} = espace:in({addme, '$1', '$2'}).
	  > espace:out({sum, X, Y, X+Y}).

    Note that the above two lines can be part of a loop in a worker
    process that runs in the background.

* evaluate and output a tuple, note that the evaluation is performed
  in a separate erlang process:

```
	> X = 1.
	> Y = 2.
	> espace:eval({sum, X, Y, fun () -> X+Y end}).
```

## Client API Library

The `espace` module can be used to perform the six operations. The
functions in turn call their corrosponding functions in the
`espace_tspace_srv` module.

| Operation | Functions    | Notes                                                                      |
|:----------|:-------------|:---------------------------------------------------------------------------|
| `in`      | in(Pattern)  | removes and returns tuple, blocks if pattern does not exist                |
| `inp`     | inp(Pattern) | non-blocking version of `in`, returns `nomatch` if pattern does not exists |
| `rd`      | rd(Pattern)  | same as `in`, but does not remove the tuple                                |
| `rdp`     | rdp(Pattern) | non-blocking version of `rd`, returns `nomatch` if pattern does not exists |
|           |              |                                                                            |
| `out`     | out(Tuple)   | adds the tuple to the tuple space                                          |
|           |              |                                                                            |
| `eval`    | eval(MFA)    | the function MFA will run as a seperate process, and `out` the result      |

### The input operations

The four input functions result in a call to the `tspool_srv` `gen_server`.

* `in` and `inp` will return a tuple, and remove it from the pool, if
  a tuple matching the pattern is found.

* `rd` and `rdp` will return a tuple, but *will not* remove it from
  the pool, if a tuple matching the pattern is found.

* `in` and `rd` will block, if a tuple matching the pattern is not
  present.

* `inp` and `rdp` will return `nomatch`, if a tuple matching the
  pattern is not present.

* All four operations, upon finding a match, will return `{Fields,
  Tuple}`, where `Tuple` is the entire matched tuple, and `Fields` is
  a list of terms corresponding to the `'$N'` terms in the pattern, if
  any.

### The output operations

* `out` will accept a tuple and store it in the tuple space.

* `eval`, like `out`, will take a tuple and store it in the tuple
  space. However, it will check and execute function definitions in
  the tuple and replace those elements with the corresponding function
  values. The processing is performed in a separate process.

### The worker function

The `espace:worker/1` function is a helper utility that lets the
application start a worker process in the background. It is similar to
`eval/1` but does not result in an `out` operation. It is useful for
starting background processes'

### Reading from a file with `espace:infile(File)`

Normally, the above operations are called via functions within Erlang
modules, which will need to be compiled when modified.

To make life easier for the `espace` programmer, an include file
mechanism allows one to put simple, `out` and `eval` operations in a
file. Below is an example of such a file, which corresponds to the
`adder1:start/0` function. Below is a copy of the file
`Examples/adder1/adder1.esp`:


```
%% this is the adder example

% start the worker processes
%
{worker, {adder1, test_add2, []}}.	% worker one
{worker, {adder1, test_sums, []}}.	% worker two

% initial set of numbers
%
{out, {add, 1, 2}}.
{out, {add, 2, 3}}.
{out, {add, 3, 5}}.

% read more numbers to be added together.
%
{include, "adder1a.esp"}.
```

The above file can be run with `espace:infile("adder1.esp")`, while in
the `Examples/adder1` directory, instead of calling `adder1:start()`,
for example starting from the top level directory:

```
$ rebar3 shell
... Erlang shell start up messages
1> cd("Examples/adder1").
2> espace:infile("adder1.esp").
... adder output
```

The contents of the file are tuples of the form `{Tag, Term}`, where
`Tag` is one of `worker`, `out` or `include`. The file is read with
`file:consult/1`, so all the rules of that function apply.

The meanings of the three types of tags should, hopefully, be clear to
the reader:

* `worker` will call `espace:worker/1` with the corresponding `Term`,
  which should be of the form `{Mod, Fun, Arg}`
* `out` will call `espace:out/1` with the corresponding `Term`
* `include` will recursively call `espace:infile/1`, where `Term`
  is expected to be a valid filename.

---
