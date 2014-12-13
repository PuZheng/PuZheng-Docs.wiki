## 引子
这里我们假设数据传输格式是JSON， 接口都围绕着该对象：

```python

class Person(object):
    
    def __init__(self, name, age, gender, email, favorite_color):
        self.name = name
        self.age = age
        self.favorite_color = favorite_color
```

1. 遵守RESTFUL风格。
2. URL参数， 传输的数据遵从一种命名方式， 或者是camel case或者unix style， 例如：
```
GET /person-list?sortBy=email&field=name,favoriteColor
```
返回数据应当是:
```JSON
[
    {
        name: "James T Kirk"，
        age: 43,
        favoriteColor: "yellow",
    }
...

]
```
因为这里都采用了camel case。
3. 用dict表示对象， 用list表示一组对象。
有些javascript背景的程序员在设计接口的时候，可能喜欢用一个list表示一个对象， 例如：
```JSON
["James T. Kirk", 43, "yellow"]
```
来表示一个Person对象， 一定不要这样做，对方不好理解你的接口
4.  如果同一对象出现在不同的接口中， 那么表现形式一定要相似。 这里相似的定义是：
  * 对于同时出现的属性， 那么键值名称，　数据类型一定要相同。
  * 没有特殊的理由，　尽量保证一个对象的表现形式相同。即使某个属性值为空，　返回NULL或者默认值。

## 附属建议
针对修改型接口，　例如PUT, POST等操作，　接口支持一个特殊参数，　当这个特殊参数SET的时候，　返回操作的详细结果。　例如：
```JSON
PUT /person/1?age=55&__verbose__=1
```
这里的*__verbose__*就是该特殊参数。　
返回的数据可以为
```JSON
{
    msg: 'success',
    result: {
        age: 55
    }
}
```
而操作
```JSON
POST /person?name=Picard&age=57&favoriteColor=yellow&__verbose__=1
```
返回的数据可以为：
```JSON
{
    msg: 'success',
    result: {
        name: 'Picard',
        age: 44,
        favoriteColor: 'yellow',
    }
}
```




