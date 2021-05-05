This is what I see for stories we'd need to do. The list is incomplete and we will see how are we with updating it.

### allow customisation for eve::load/eve::store outside of EVE.
@jfalcou says there is already a good way to do it in which case this is a noop.

### move aligned_ptr from `std::size_t` to `fixed`.
https://github.com/jfalcou/eve/issues/669
This will allow us for more consistency across places.

### introduce `eve::cardinality_v<I>` 

We need a customisable traits `cardinality`. Can, for example, behave like `std::iterator_traits`.
For pointers - `eve::expected_cardinality`. For everything else is a typedef.

### change behaviour for `load(aligned_ptr)`

If we are going to have `cardinality` for `aligned_ptr` that cardinality should match the provided alignment.
And `load(aligned_ptr<T, N>)` should return `wide<T, N>` and not `wide<T, expected_cardinality<N>>` (unless N is overwritten).

### Introduce `unaligned_ptr<T, N>`

This is a pointer with an attached to it cardinality.
Supports load/store.
I am not sure if we want to support custom N. Maybe instead we want to remove custom N from load?

### `cardinality_cast<eve::fixed>` customisation point. 

Should allow customisation.

`cardinality_cast<N>(T*) -> unaligned_ptr<T, N>`
`cardinality_cast<eve::expected_cardinality<T, N>>(unaligned_ptr<T, N>) -> T*`

`cardinality_cast<M>(aligned_ptr<T, N>) requires(M::value <= N::value) -> aligned_ptr<T, M>`

Not sure if we need `M::value > N::value` or what should it do. We should probably skip it at the moment.

### `remove_alignment(it)` customisation point. `unaligned_t<I>` helper.

For `T*` and `unaligned_ptr` should be a no-op.
For `aligned_ptr` should return `T*` or `unaligned_ptr<T, N>`
Typedef `unaligned_t<I> = decltype(remove_alignment(std::declval<I>()))`;

### interoperability between `aligned_ptr` and `unaligned_t<aligned_ptr>`

We should be able to interoperate between them, like `operator==` and `operator-`.