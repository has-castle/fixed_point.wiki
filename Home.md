Welcome to the fixed_point wiki!

# Policies

## Additive arithmetic operators

* Only allow `+` or `-` if fractional parts agree. Return type is the same.
* Pre-shift right-hand side and result in left-hand type.
* Pre-shift lower-range side to 

## Multiplicative operators

* Allow any `*` or `/` and the result takes up the type it needs to without shifting.
* Pre-shift right side and result in left-hand type.
* Post-shift result and result in left-hand type.

## Modulo operator

* Only allow `%` if fractional parts agree. Return type is the same.