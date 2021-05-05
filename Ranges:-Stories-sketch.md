This is what I see for stories we'd need to do. The list is incomplete and we will see how are we with updating it.

### allow customisation for eve::load/eve::store outside of EVE.
@jfalcou says there is already a good way to do it in which case this is a noop.

### `eve::iterator<T, N>` class

Has just one pointer (ptr) to T or const T inside.

Supports `eve::load[ignore](eve::iterator<T, N>)` -> eve::load[ignore](ptr, N{});
`eve::store[ignore]`

operators: + - <=>

has a `static constexpr N cardinality;`

### `eve::aligned_iterator<T, N>`

Has one `aligned_ptr<T, N>` member. 
Can be converted to `iterator` at the same position via 
`eve::remove_alignment` that should be customisable outside of `eve` namespace.

Is comparable against `iterator`. 
You can do pointer arithmetic between `iterator` and `aligned_iterator`.

### `cardinality_cast<eve::fixed>` customisation point. 

Should allow customisation.

`cardinality_cast<N>(eve::iterator<T, M>) -> eve::iterator<T, N>`

`cardinality_cast<M>(eve::aligned_iterator<T, N>) requires(M::value <= N::value) -> eve::aligned_iterator<T, M>`

Not sure if we need `M::value > N::value` or what should it do. We should probably skip it at the moment.
