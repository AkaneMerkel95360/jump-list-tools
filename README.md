# jump-list-tools

A sorted linked list with skip pointers for logarithmic search and insertion.

```js
import { SkipList } from 'jump-list-tools';

const list = new SkipList((a, b) => a - b);
list.insert(3);
list.insert(1);
list.insert(2);
console.log(list.toArray()); // [1, 2, 3]
console.log(list.contains(2)); // true
console.log(list.get(0)); // 1
list.remove(2);
console.log(list.toArray()); // [1, 3]
```

## Why this exists

A plain sorted linked list gives O(n) search. Adding skip pointers — forward
links at multiple levels — brings average search and insertion down to
O(log n). The trade-off is extra memory for the forward pointers and a more
complex insertion routine. This library uses a deterministic level assignment
(cycling 1..16) instead of randomness so that behaviour is reproducible and
tests never flake.

## Edge case

The list requires a comparator function. If you pass values that the
comparator cannot order (e.g., mixing types), the list may become unsorted
and searches will fail. Always use a comparator consistent with your value
type. Duplicate values are allowed and are kept in insertion order among
equals.

## Performance

The window keeps a bounded buffer, so `push` is constant time and memory does not
grow with the length of the stream. `peak` and `trough` are linear in the window
size, which is the trade that keeps `push` cheap.

## Limitations

Values are coerced to floats, so very large integers lose precision. If you need
exact integer aggregates over a window, this is the wrong tool.

## Design notes

The window stores values eagerly rather than keeping running aggregates. Running
sums drift with floating point over long streams, and recomputing from a small
buffer is cheap enough that the drift is not worth the speed.

## Contributing

Issues and pull requests are welcome. Please keep the dependency list empty —
that constraint is the point of the project, not an oversight.

