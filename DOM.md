# DOM
严格来说SCRIPT的TYPE属性应该设置为application/javascript，但是由于IE不支持这个，所以平时我们不得不写成text/javascript或者直接去掉type。

# JavaScript 的基本类型
## Number
在JavaScript里所有的Number都是浮点型的，当声明一个数字变量的时候，记得不要使用任何引号。
## String
JavaScript里声明字符串特别简单，和其它语言一样，在JS里使用单引号或双引号都可以。
## Boolean
布尔类型用于条件判断，布尔类型是只有2个值：true和false。任何使用逻辑操作符的比较都会返回布尔值。

“===”也是比较操作符，不仅比较数值，还比较类型。
## Function
函数是特殊的对象。
## Array
数组也是特殊的对象，它包含了一批值（或对象），访问这些数据的话需要使用数字索引
## Object
一个对象是一个key-value的集合，和数组相似，唯一的不同是你可以为每个数据定义一个名称。