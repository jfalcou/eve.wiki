
## Difference from STL/ranges.
Differences are:
* We do not support non-contiguous iterators.
* We do not step by 1
* The `while (f != l) ++f;` while trivial for STL is not for us and needs to be reused between algorithms.
* One `operator*` for both load and store do not work for us - we need different operations.

## Examples

Here are some of the things we would like to be iterators or at least be usable in the interface level in place of iterators (there is a possibility of some conversion layer).

* pointer
* `aligned_ptr`
* `converting_iterator` (that loads from an iterator of one type and converts it to another using load(as) that we don't have yet.
* `zip_iterator<iterator, ...>` - loads and stores to multiple parallel iterators
* `std::vector::const_iterator`
* `reverse_iterator` (on load/store reverses the wide).

## Dealing with cardinality

SIMD ranges iteration needs to know how many elements are in one block (cardinality).

There are two options:
 * pass cardinality independently.
 * attach the notion of cardinality to the iterator.

The problem with the second approach is that it doesn't work terribly well for `aligned_ptr`.
You cannot add an arbitrary number < alignment to `aligned_ptr` and neither you can load a `wide` of bigger cardinality from it.

Therefore at the moment we think that cardinality should be attached to the iterator.

## Fundamental iterator interface

This is not a complete iterator interface but it's the very minimum.
We propose that the operations for iterators should be in `eve` namespace and be extensible via `tagged_dispatch`.

* `eve::load[ignore](it)` (for input) or `eve::store[ignore](it)` (for output)

For ptr or aligned ptr these operate on wide. However for `zip_iterator` they should operate on `tuple` of components. There should be some type traits way to get the type that iterators operate on, like `eve::wide_value_type` or smth.

* operator+=(std::ptrdiff_t n) [n must be divisible by cardinality<I>]

We need to be able to advance. For unrolling we need to be able to advance by multiple cardinalities at one step. We also don't have a single example of an iterator where this can't be an arbitrary number divisible by cardinality, so we don't see any reason to relax this requirement.

These two requirements enough for implementing something like `any` or `transform` in-place.

