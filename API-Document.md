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
 sa.defaulted(any)   | -      | `any`             | 属性不存在时的默认值
 sa.min(minNum)      | number | `minNum`          | 当数据类型为`number`时，校验数字最小值为`minNum`；当数据类型为`array`时，校验数组长度最小值；当数据类型为`string`时，校验字符串长度最小值。如果pun中无法获取数据类型，则将数据类型设定为`number`（低优先级设定）
 sa.max(maxNum)      | number | `maxNum`          | 通sa.min，校验最大值。
 sa.keys(object)     | object | same as sa.object | 校验对象的字段，未枚举的字段将被移除。如果其中某个字段为非法数据，则整个对象认为是非法数据。
 sa.filter(param)    | array  | same as sa.array  | `value`为数组且对数组的每一项进行校验，过滤掉其中的非法数据
 sa.each(param)      | array  | same as sa.array  | `value`为数组且对数组的每一项进行校验，如果其中存在非法数据，则认为整个数组为非法数据。
 sa.regexp(RegExp)   | string | same as sa.string | `value`为字符串且通过`RegExp.test(value)`校验数据
 sa.expect(func)     | -      | `null`            | `func(value)`接收待校验的数据作为参数，返回`Boolean`。自定义校验



## Priority of Default Value

1. sa.defaulted(defaultedValue): defaultedValue
2. sa.valid(array)/sa.oneOf(array): array(0)
3. the value of sanitize function auto set.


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


## sa.invalid(array)[TODO]

设定非法值，`value`不可以是`array`中的数值。如果在`array`中则默认返回null。


### sa.keys(object)

1. 通过`sa.required.key(object)`，在`value`不是`Object`类型的时候报错。

###### 注意：虽然`sa.object.key(object).required`能够起到相同的效果，但是由于`.key(object)`的参数往往需要换行，这样写不易于阅读和理解。


## sa.filter(param)

1. 可以使用`sa.array.defaulted([1, 2, 3]).filter()`将默认值设置为`[1, 2, 3]`。
2. 通过`sa.required.filter()`，在`value`不是数组时抛出一个错误。
3. sa.filter(sa.number): 数组的每一项都是数字，如果不是，`sa.number`会将其设置为NaN。
4. sa.filter(sa.number.required): 过滤掉数组中的非数字
5. sa.filter({ a: sa.number.required })：等价于`sa.filter(sa.keys({ a: sa.number.required }))`  
  数组的每一项都是一个Object，且Object.a必须是number类型。如果Object不符合要求，则过滤掉。

我们可以看出`sa.filter`的特点就是，数组中的某一项如果上报错误，则会被过滤掉。
这样可以避免非法数据的进一步处理，最终导致界面展示错误的数据引起误操作。



## TODO

 API                 | pun    | default           | description
 --------------------|--------|-------------------|---------------------------------
 sa.invalid(array)   | -      | -                 | 设定非法数值
 sa.map(param)`      | -      | -                 | param`可以是一个`Object`（映射）或者是一个`function`。
 sa.warn             | -      | -                 | 出现非法数据时的额外处理函数，可用于报警和打日志。对消毒结果无影响
 sa.map              | object | same as sa.object | 校验object的每个key-value的value值
 sa.diff(object)     | object | same as sa.object | 深度遍历`value`与参数`object`的每一个键值，并删除其中值相同的键。
 sa.integer          | number | -                 | 当数据类型为`string`时，校验`value`必须为字符串形式的整数（`/\d*/`）；当数据类型为`number`时，校验`value`必须为整数数字。当没有其他API在pun中指定数据类型时，此API将会将pun中的数据类型指定为`number`。
 sa.float            | number | -                 | 类似`sa.integer`，`value`为浮点数（`/\d*\.\d*/`)
 sa.decimal(num)     | number | -                 | 类似`sa.float`，指定`value`的小数位数（`.toFixed(num)`)
 sa.valid(map)       | -      | `Object.entries(map)[0][1]` | 支持传入map







