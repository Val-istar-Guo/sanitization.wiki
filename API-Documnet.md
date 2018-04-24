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

这是一个非常灵活的API，再不同的组合中有不同的含义，我来举几个例子：

* `sa.number.min(5)`：`value`是数子并且大于等于5，如果不符合预期则返回NaN。
* `sa.number.min(5).require`：`value`是数子并且大于等于5，如果不符合预期则报错。
* `sa.string.min(5)：`value`是字符串并且长度大于等于5，如果不符合预期则返回`''`。
* `sa.array.min(5)：`value`是数组并且数组长度大于等于5，如果不符合预期返回`[]`。
* `sa.array.min(5).default([1, 2, 3])：`value`是数组并且数组长度大于等于5，如果不符合预期返回`[1, 2, 3]`。
* `sa.min(5)`：省略类型则默认为`number`类型，即为`sa.number.min(5)`的语法糖。

## sa.max(maxNumber)

同上，设置最大值不能超过maxNumber。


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


















