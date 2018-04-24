# API Document

The `value` in the article is the value to be verified

## sa.default

## sa.require

## sa.min(minNumber)

Syn sugar for `sa.number.min`

## sa.max(maxNumber)

Syn sugar for `sa.number.max`

## sa.require()

## sa.regex(RegExp)

if `RegExp.test(value)` is return false, it will return null by default.
Unless you manually invoke `.defaulted()`.
if you want throw an error, manually invoke `.required()`

## sa.enum(array)

The `value` should be one of `array`.
if not, it will return the first item in `array`.

## sa.keys(object)

Syn suger for `sa.object.keys(object)`.
when `value` isn't an object, it will be set as an `{}`.

## sa.filter(sanitizeFunc)

Syn suger for `sa.array.filter`.
when `value` isn't an array, it will be set as an `[]`.
Unless you manually invoke `sa.array.require.filter()`, and this will be throw an error.
Or you can invoke `sa.array.default(defaultArray).filter()` to set the default value you want.

## sa.filter(object)

Syn suger for `sa.filter(sa.keys(object))`.

## sa.each(sanitizeFunc)

Syn suger for `sa.array.each()`
when `value` isn't an array, it will be set as an `[]`.
Unless you manually invoke `sa.array.require.filter()`, and this will be throw an error.
Or you can invoke `sa.array.default(defaultArray).filter()` to set the default value you want.

## sa.number

The `value` should be number,
if not, it will return NaN by default.

### .min

### .max

### .default

### .require


## sa.string

### .min

### .max

### .default

### .require


## sa.array

### .min

### .max

### .default

### .require


## sa.bool

### sa.default

### sa.require


## sa.object

### .keys


















