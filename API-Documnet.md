# API 文档

sanitization的api可以进行自由的组合，根据组合顺序的不同会产生不同的效果。不过需要注意，一些前后矛盾的组合会导致报错。



###### 在API的介绍中`value`代表待消毒的值。

## sa.defaulted(defaultValue)

如何内容不符合预期，则返回`defaultValue`。

###### `sa.defaulted(param)`会将预测属性`defaultValue`设置为`param`。其他api执行时会根据预测的`defaultValue`，在不符合预期时设置默认值。


## sa.required

默认情况下，sanatization的任何api在输入值不符合预期的时候，都不会报错，而是返回一个默认值（根据预测的`defaultValue`，如果`defaultValue`不未设置则API会自动设置一个API内置默认值。

如果手动调用了`.required`，则在数据不符合预期时抛出一个错误。表明这个数据不合法、不可以使用、不可以用于渲染。

例如：`value = null`，使用`sa.number(value)`则会得到`NaN`，
而使用`sa.number.required`则会抛出一个错误。

抛错是个很有用的功能，对于验证一个数字数组，可以通过`sa.filter(sa.number.required)`将数组中非数字过滤掉。
`sa.filter`将在后面介绍。

###### `sa.required`本质是将`预测属性`required`设置为`true`，其他api在运行时会检测预测属性，如果`required === true`，则抛出错误而不是设定默认值。


## sa.min(minNumber)

这是一个非常灵活的API。在预测类型不一样的情况下，有不同的含义，我来举几个例子：

* `sa.number.min(5)`：`value`是数子并且大于等于5，如果不符合预期则返回NaN。
* `sa.number.min(5).required`：`value`是数子并且大于等于5，如果不符合预期则报错。
* `sa.string.min(5)：`value`是字符串并且长度大于等于5，如果不符合预期则返回`''`。
* `sa.array.min(5)：`value`是数组并且数组长度大于等于5，如果不符合预期返回`[]`。
* `sa.array.min(5).defaulted([1, 2, 3])：`value`是数组并且数组长度大于等于5，如果不符合预期返回`[1, 2, 3]`。
* `sa.min(5).filter({ a: sa.string }): 由于调用了`filter`所以`value`类型预测为{ type: `array` }，`min`表示数组长度不能小于5。
* `sa.min(5)`：省略类型则默认为`number`类型，即为`sa.number.min(5)`的语法糖。


## sa.max(maxNumber)

同上，设置最大值不能超过maxNumber。


## sa.expect(func)

TODO


## sa.regexp(RegExp)

使用`RegExp.test(value)`来验证`value`，如果验证失败，则默认返回`value`值（因为无法自动生成一个符合正则的字符串）。
你可以通过`sa.regexp(yourRegExp).defaulted(defaultValueYouWant)`来自定义默认值。


## sa.valid(array)

`value`必须为`array`中的某一个枚举值。
如果`value`不在`array`中，则默认返回`array[0]`


## sa.number

`value`为数字类型。如果不是数字类型，默认返回NaN。

## sa.string

`value`为字符串类型。如果不是字符串类型，默认返回`''`。

## sa.array

`value`为数组类型。如果不是数组类型，默认返回`[]`。

## sa.object

`value`为Object且不是数组。不满足条件默认返回`{}`。


## sa.stringify

将数据内容转化为字符串。
举个例子：`sa.number.stringify` 会将内容转化为NaN或者数字。`.stringify`可以将NaN转化为`''`，数字转化为对应字符串。

* 如果`value = '123'`，则`sa.number`输出为`123`，`sa.number.stringify`输出为`'123'`；
* 如果`value = []`，则`sa.number`输出为`NaN`，`sa.number.stringify`输出为`''`；
* 如果`value = 123`，则`sa.number`输出为`123`，`sa.number.stringify`输出为`'123'`；

当你的需要用数据填充表单的时候，这个API将会非常有用。


## sa.keys(object)

`sa.object.keys(object)`的语法糖。
如果`value`不是一个`Object`，由于`sa.object`会将其默认转化为`{}`，所以`.key(object)`的输入值实际为空对象。
当然你也可以通过`sa.object.defaulted({ a: 1 }).key(object)`将默认值设置为`{ a: 1}`。
或者是通过`sa.object.required.key(object)`，在`value`不是`Object`类型的时候报错。

###### 注意：虽然`sa.object.key(object).required`能够起到相同的效果，但是由于`.key(object)`的参数往往需要换行，这样写不易于阅读和理解。


## sa.filter(param)

`sa.array.filter`的语法糖。
如果`value`不是数组，则会被默认设置为`[]`。
当然你同样可以使用`sa.array.defaulted([1, 2, 3]).filter()`将默认值设置为`[1, 2, 3]`。
或是通过`sa.array.required.filter()`抛出一个错误。


参数`param`可以为一个消毒函数、或者是一个Object，为了方便理解，我们来举个例子：

* sa.filter(sa.number)
  数组的每一项都是数字，如果不是，`sa.number`会将其设置为NaN。
* sa.filter(sa.number.required)
  
* sa.filter({ a: sa.number.required })：等价于`sa.filter(sa.keys({ a: sa.number.required }))`  
  数组的每一项都是一个Object，且Object.a必须是number类型。如果Object不符合要求，则过滤掉。

我们可以看出`sa.filter`的特点就是，数组中的某一项如果上报错误，则会被过滤掉。
这样可以避免非法数据的进一步处理，最终导致界面展示错误的数据引起误操作。


## sa.each(param)

这个API与`sa.filter`非常相似，不同之处在于，如果数组某一项上报错误，则会导致整个数组消毒失败并上报错误。
与`sa.filter`配合使用可以处理一些特殊场景。

## sa.map(param)

`param`可以是一个`Object`（映射）或者是一个`function`。


## Pun

sanitization 的链式调用中部分api会进行属性预测，用于简化我们的书写。如果我们这样写`sa.array.min(1).filter({/* more code */})`，`sa.filter`已经隐含了`value`必须为数组的含义，我们可以不需要写`sa.array`，从而简化成`sa.min(1).filter({/* more code */})`。

这里要注意，虽然`sa.min(1)`在`sa.filter({/* more code */})`之前调用，但是预测与执行顺序无关，并且影响整个链式调用的结果。在整个链式调用中，部分API的会产生预测的属性。然后在验证数值的时候，链式调用的每一个环节都会根据预测的属性调整自身函数行为。这其中最明显的就是`sa.min`和`sa.max`。

以下展示带有预测属性的API，熟悉它们可以简化你的书写：


 预测属性      | 类型     | 含义
 -------------| ------- | -----------------------------------------------------------------
 type         | String  | `value`的数值类型（'number'，'string'，'object'，'boolean'，'array'）
 required     | Boolean | `value`是否必须复合预期。如果数值不符合预期，则认为是异常数据，抛出错误。此数据为异常数据
 defaultValue | Any     | `value`如果数值不符合预期时的默认值


 api                 | 预测属性
 ------------------- | ---------------------
 sa.number           | `{ type: 'number' }`
 sa.string           | `{ type: 'string' }`
 sa.regexp           | `{ type: 'string' }`
 sa.object           | `{ type: 'object' }`
 sa.bool             | `{ type: 'boolean' }`
 sa.keys             | `{ type: 'boolean' }`
 sa.array            | `{ type: 'array' }`
 sa.filter           | `{ type: 'array' }`
 sa.each             | `{ type: 'array' }`
 sa.defaulted(param) | `{ defaultValue: param }`
 sa.required         | `{ required: true }`












