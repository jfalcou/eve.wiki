div  in the standard  computes quotient and remainder of integer division

--------------------------------------------------------------------------
prerequisites

is_bitwise_logical (for is_equal)
is_simd_logical
scalar_of_t

--------------------------------------------------------------------------
operators

unary_plus, unary_minus                              **done on branch unary_ops**

split_mul, mul, divides, 
logical_and, logical_or, logical_not, logical_xor, logical_andnot,
logical_notand, logical_ornot, logical_notor. 

--------------------------------------------------------------------------
shifts
assert_good_shift (needs extract)  and extract              **done on branches extract and shl**

shl (arithmeticand logic) + `operator<<`         **done on branch shl**

shr (arithmetic) + `operator>>`  done on branch shr

bitwise_shl, bitwise_shr, bitwise_shift

bitwise_ror, bitwise_rol, bitwise_rot 

---------------------------------------------------------------------------
Fundamental operations

bits  -> renvoie `bcast<as_integer<T,unsigned>>(x)`

---------------------------------------------------------------------------
Constants
MZero                          **done on branch unary_ops** (used by unary_minus)

MInf, Inf, Nan                 **done**

Ajout d'un objet constant constant_ pour optimization

--------------------------------------------------------------------------
Classification and comparison and essential predicates

in parallel with comparison operators :

is_equal **done and merged** 

is_not_equal **done  and merged** 

is_eqz  **done  and merged**  

is_nez **done  and merged**  

is_finite needs is_eqz

is_inf needs abs

is_unordered  needs logical_or

is_nan needs is_unordered

is_normal, signbit, is_ greater, is_greaterequal

is_less, is_lessequal, is_lessgreater, is_unordered, fpclassify

(note the underscore with is not in the standard : these functions returns logical values not bool
in the general case)
+
is_ordered and all negative tests as is_notless etc. which differs for floating points related entries
also zero comparisons as is_gez etc.

is_invalid

is_negative, is_positive just test the signbit for reals

---------------------------------------------------------------------------
Tests simd

if_else.hpp
if_not_else.hpp

Les fonctions type: if_allbits_else etc... deviennent
if_else(cond, var, zero_)

Masquage de fonction `inc[x<0](a)`  `inc.not[x<0](b)`;

---------------------------------------------------------------------------
Nearest integer floating point operations 

 ceil,  floor,  trunc,  round,  nearbyint
iceil, ifloor, itrunc, iround, inearbyint

significants, clamp

Check old code for nearbyint

---------------------------------------------------------------------------
Basic operations

abs, sqrt, fmod, remainder, max, min, fdim
rec, frac, average, dist, sign, signnz, dec, inc, oneminus, rsqrt,saturate

detail: refine_rsqrt, refine_rec

---------------------------------------------------------------------------
IEEE  Floating point manipulation functions 

frexp, ldexp, modf, scalbn, ilogb, logb, nextafter, copysign
+
mantissa, exponent, (exponentbits), bitinteger and bitfloating (required by nextafter) 
lo, high, negate, negatenz, ulp, ulpdist
ifrexp, eps

A verifier si fusionnable : prev, next predecessor, successor,

---------------------------------------------------------------------------
bit operations

firstbitset, firstbitunset, ffs, clz, ctz, popcnt, bitwise_reverse
Detail: hmsb

---------------------------------------------------------------------------
fma functions

fma, fms, fnma, fnms + correct_fma

---------------------------------------------------------------------------
More predicates

is_denormal, is_normal, is_notdenormal, isnot_normal, is_even, is_odd
is_equal_with equal_nans, is_not_equal_with_equal_nans, is_flint, majority

---------------------------------------------------------------------------
horizontal functions

all, any, none, nbtrue, exactly_n
maximum,  minimum, sum, prod
contains, contains_c (?)

---------------------------------------------------------------------------
conversions

cast(x, as<T>() ) cast[saturate](x, as<T>() )

---------------------------------------------------------------------------
utilities

tenpower, twopower A VOIR SI SURVIE

---------------------------------------------------------------------------
Exponential functions 

exp, exp2, exp10, expx2, expm1
log, log2, log10, log1p

---------------------------------------------------------------------------
Power functions 

pow, sqrt, rsqrt, cbrt, hypot, sqrt1pm1, sqrt_abs, nthroot

---------------------------------------------------------------------------
Trigonometric functions 

sin, cos, tan, acos, asin, atan, atan2
cot, acot, sec, asec, csc, acsc  
sinc, sincos

and all variants in degree and radian (xxxdeg, xxxpi) are done with:
`sin[deg_]`, `cos[pi_]` etc...


---------------------------------------------------------------------------
Hyperbolic functions 

sinh, cosh, tanh, acosh, asinh, atanh
sinhcosh, sinhc, sech, asech, csch, acsch

---------------------------------------------------------------------------
Error and gamma functions 

erf, erfc, tgamma, lgamma
erfcx, signgamma, stirling

---------------------------------------------------------------------------
more minmax

maxnum, minnum, maxmag, minmag, maxnummag, minnummag

---------------------------------------------------------------------------
Cumulative functions

cummax, cummin, cumsum, cumprod,

---------------------------------------------------------------------------
shuffles

lookup
shuffle
swapbytes, broadcast, slide

Modificateur de shuffle:
`repeat_lower_`, `repeat_upper_`
`interleave_even_`, `interleave_odd_`, `deinterleave_even_`, `deinterleave_odd_`

Plus tard: interleave_first, interleave_second, deinterleave_first, deinterleave_second

---------------------------------------------------------------------------
lexicographical ordering

compare_equal, compare_greater_equal, compare_greater, compare_less_equal, compare_less, compare_not_equal

---------------------------------------------------------------------------
complex provisions

is_real, is_not_real, is_imag, is_not_imag, arg, conj, sqr_abs

---------------------------------------------------------------------------
decorators

plain_, pedantic_, saturated_, raw_, restricted_
ils se palcent dans []

---------------------------------------------------------------------------
saturated operations

add, sub, mul, div, inc, dec, dist supporte la syntaxe `add[saturated](x)`

---------------------------------------------------------------------------
En interne

two_add, two_prod, two_split
group, groups
split(), split(upper/lower)
horn, horn1
nextpow2, quadrant
safe_min, safe_max
rem_pio2_cephes.hpp
rem_pio2.hpp
rem_pio2_medium.hpp
rem_pio2_straight.hpp
