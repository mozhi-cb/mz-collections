# mz_collections

Stack, queue, counter and set data structures for Mozhi. The factories
(`new_stack`, `new_queue`, `new_set`) return maps whose fields are closures
over a shared container, so the collection state stays live for as long as
you hold the returned map. Counters are plain `string -> int` maps, which
keeps them easy to inspect, serialize and pass around.

## Install

```
mz i github:mozhi-cb/mz-collections@v1.0.0
```

## Quick start

```mozhi
import mz_collections

let stack = mz_collections.new_stack()
stack["push"](1)
stack["push"](2)
echo(string(stack["pop"]()))  # 2

let counter = mz_collections.new_counter(["a", "b", "a"])
echo(string(counter["a"]))    # 2
echo(mz_collections.counter_top(counter))  # a
```

Note: collection methods are closures stored in the returned map, so they are
called with bracket syntax, e.g. `stack["push"](1)` and `stack["pop"]()`.

## API

### new_set(arr) -> set | {ok: false, error: string}
Builds a set (unique elements, insertion order preserved) from an array.
Returns an error map if `arr` is not an array.
The returned set exposes four methods (bracket-call them):
- `set["add"](v) -> bool` — inserts `v`; `true` if inserted, `false` if already present.
- `set["has"](v) -> bool` — membership test using `==` semantics.
- `set["to_arr"]() -> array` — elements in insertion order (fresh copy).
- `set["size"]() -> int` — number of elements.
Example: `mz_collections.new_set([1, 2, 2])["size"]()` → `2`.

### new_stack() -> stack
Builds an empty LIFO stack. Methods (bracket-call):
- `stack["push"](v) -> int` — pushes `v`, returns the new size.
- `stack["pop"]() -> value | null` — removes and returns the top value, `null` when empty.
- `stack["peek"]() -> value | null` — top value without removing, `null` when empty.
- `stack["size"]() -> int` — number of items.
- `stack["is_empty"]() -> bool`.
- `stack["clear"]() -> null` — removes all items.
Example: `stack["push"](7)` then `stack["pop"]()` → `7`.

### new_queue() -> queue
Builds an empty FIFO queue. Methods (bracket-call):
- `queue["enqueue"](v) -> int` — appends `v`, returns the new size.
- `queue["dequeue"]() -> value | null` — removes and returns the front value, `null` when empty.
- `queue["peek"]() -> value | null` — front value without removing, `null` when empty.
- `queue["size"]() -> int` — number of items.
- `queue["is_empty"]() -> bool`.
- `queue["clear"]() -> null` — removes all items.
Example: `queue["enqueue"](1)` then `queue["dequeue"]()` → `1`.

### set_union(a, b) -> set | {ok: false, error: string}
New set with every element of `a` followed by every element of `b` (deduplicated).
`a` and `b` must be sets built by `new_set`; otherwise an error map is returned.
Example: `set_union(new_set([1]), new_set([1, 2]))["to_arr"]()` → `[1, 2]`.

### counter_add(c, v) -> int | {ok: false, error: string}
Adds one occurrence of the string `v` to the counter map `c` and returns the
new count. Returns an error map if `c` is not a counter map (all values must
be ints) or `v` is not a string.
Example: `counter_add({"a": 1}, "a")` → `2`.

### counter_top(c) -> string | null | {ok: false, error: string}
Returns the most frequently counted string of the counter map `c`; ties are
broken by first insertion order. Returns `null` for an empty counter and an
error map if `c` is not a counter map with int counts.
Example: `counter_top({"a": 2, "b": 1})` → `"a"`.

### new_counter(arr) -> {string: int} | {ok: false, error: string}
Builds a counter map (string value → int count) from an array of strings.
Returns an error map if `arr` is not an array or contains non-string elements.
Example: `new_counter(["a", "b", "a"])` → `{a: 2, b: 1}`.

### set_intersect(a, b) -> set | {ok: false, error: string}
New set with the elements of `a` that are also in `b` (in `a`'s insertion
order). Both arguments must be sets built by `new_set`.
Example: `set_intersect(new_set([1, 2]), new_set([2, 3]))["to_arr"]()` → `[2]`.

### set_difference(a, b) -> set | {ok: false, error: string}
New set with the elements of `a` that are not in `b` (in `a`'s insertion
order). Both arguments must be sets built by `new_set`.
Example: `set_difference(new_set([1, 2]), new_set([2, 3]))["to_arr"]()` → `[1]`.

## Testing

```
mz test
```

## License

MIT — see LICENSE.
