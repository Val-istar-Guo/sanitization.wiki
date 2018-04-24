# API 文档

sanitization的api可以进行自由的组合，根据组合顺序的不同会产生不同的效果。不过需要注意，一些前后矛盾的组合会导致报错。

###### 在API的介绍中`value`代表待消毒的值。

## sa.defaulted(defaultValue)

如何内容不符合预期，则返回`defaultValue`


## sa.required

默认情况下，sanatization的任何api在输入值不符合预期的时候，都不会报错，而是返回一个默认值。
如果手动调用了`.required`，则会抛出一个错误表示这个值不合法、不可以使用、不可以用于渲染。

例如：如果我们的待消毒的值`value = null`，使用`sa.number`则会返回`NaN`，
而使用`sa.number.require`则会抛出一个错误。

抛错是个很有用的功能，对于验证一个数字数组，可以通过`sa.filter(sa.number.require)`将数组中非数字过滤掉。
`sa.filter`将在后面介绍。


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


















