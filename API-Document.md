# API 文档

sanitization的api可以进行自由的组合，根据组合顺序的不同会产生不同的效果。不过需要注意，一些前后矛盾的组合会导致报错。

###### 在API的介绍中`value`代表待消毒的值。

## 基础类型

 API          | default    | description
 -------------|------------|---------------------------------
 sa.any       | -          | 任意类型
 sa.number    | `NaN`      | `value`为数字类型
 sa.string    | `''`       | `value`为字符串类型
 sa.array     | `[]`       | `value`为数组类型
 sa.object    | `{}`       | `value`为对象类型且不是数组
 sa.func      | `() => {}` | `value`为函数类型
 valid(array) | `array[0]` | 设置白名单，`value`必须为array中的一个值
 oneOf(array) | `array[0]` | sa.valid的语法糖


## 校验类型

 API                 | pun    | default           | description
 --------------------|--------|-------------------|---------------------------------
 sa.required         | -      | -                 | 属性必须存在，否则认为是非法数据
 sa.defaulted(any)   | -      | any               | 属性不存在时的默认值
 sa.min(number)      | number | number            | 当数据类型为`number`时，校验数字最小值为`number`；当数据类型为`array`时，校验数组长度最小值；当数据类型为`string`时，校验字符串长度最小值。如果pun中无法获取数据类型，则将数据类型设定为number（低优先级设定）
 sa.max(number)      | number | number            | 通sa.min，校验最大值。
 sa.keys(object)     | object | same as sa.object | 校验对象的字段，未枚举的字段将被移除。如果其中某个字段为非法数据，则整个对象认为是非法数据。
 sa.filter(param)    | array  | same as sa.array  | 对数组的每一项进行校验，过滤掉其中的非法数据
 sa.each(param)      | array  | same as sa.array  | 对数组的每一项进行校验，如果其中存在非法数据，则认为整个数组为非法数据。
 sa.regexp(RegExp)   | string | same as sa.string | 数据必须为字符串且通过`RegExp.test(value)`校验数据
 sa.expect(func)     | -      | `null`            |`func(value)`接收待校验的数据作为参数，返回`Boolean`。自定义校验
 

## Example

### sa.min(minNumber)

这是一个非常灵活的API。在数据类型不一样的情况下，有不同的含义，我来举几个例子：

* `sa.number.min(5)`：`value`是数子并且大于等于5，如果不符合预期则返回NaN。
* `sa.number.min(5).required`：`value`是数子并且大于等于5，如果不符合预期则上报错误。
* `sa.string.min(5)：`value`是字符串并且长度大于等于5，如果不符合预期则返回`''`。
* `sa.array.min(5)：`value`是数组并且数组长度大于等于5，如果不符合预期返回`[null, null, null, null, null]`。
* `sa.array.min(5).defaulted([1, 2, 3])：`value`是数组并且数组长度大于等于5，如果不符合预期返回`[1, 2, 3]`。
* `sa.min(5).filter({ a: sa.string }): 调用`.filter`意味着数据类型为数组，此时`min`表示数组长度不能小于5。
* `sa.min(5)`：无法判断类型时默认为`number`类型，即为`sa.number.min(5)`的语法糖。


## sa.regexp(RegExp)

使用`RegExp.test(value)`来验证`value`，如果验证失败，则默认返回`value`值（因为无法自动生成一个符合正则的字符串）。
你可以通过`sa.regexp(yourRegExp).defaulted(defaultValueYouWant)`来自定义默认值。


## sa.valid(array)

`value`必须为`array`中的某一个枚举值。
如果`value`不在`array`中，则默认返回`array[0]`

## sa.oneOf(array)[TODO]

sa.valid(array)的语法糖

## sa.invalid(array)[TODO]

设定非法值，`value`不可以是`array`中的数值。如果在`array`中则默认返回null。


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



## sa.expect(func)[TODO]

自定义消毒












