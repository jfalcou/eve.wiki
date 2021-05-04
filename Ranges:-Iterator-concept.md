## Iterator concept.

Fundamentally we need a different notion of an iterator than the STL/ranges.
Differences are:
* We do not support non-contiguous iterators.
* We do not step by 1
* The `while (f != l) ++f;` while trivial for STL is not for us and needs to be reused between algorithms.
* One `operator*` for both load and store do not work for us - we need different operations.

Examples of the things we would like to call iterator:
* Pointer
* `aligned_ptr`
* `converting_iterator` (that loads from an iterator of one type and converts it to another using load(as) that we don't have yet.
* `zip_iterator<iterator, ...>` - loads and stores to multiple parallel iterators
* `reverse_iterator` (on load/store reverses the wide).

Fundamentally they are