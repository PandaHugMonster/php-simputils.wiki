_Here will be mentioned just a basic recommendations and guidelines for now._

## General conventions

### `$self` (with a dollar sign)
It has absolutely different meaning from the `self` (without dollar sign).

`$self` (with a dollar sign) - should be considered as `$this` but used for external functions/callbacks/closures/lambda functions etc.

So if you prepare a callback or a closure, and it suppose to have a self-reference to the object, that will be using that callback.

Ideally it should be defined as a first parameter.

P.S. Keep in mind that the class/object that will be using that callback, must supply "$this" to that callback.
