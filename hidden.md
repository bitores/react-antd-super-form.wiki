配置一(不占空间)
```js
{
    type: "hidden",
    key: "xxx"
}
```
配置二(占用空间)
```js
{
    type: "input",
    key: "xxx",
    hidden: true
}
```
隐藏域的两种配置方法
妙用:
1. 提交一些固定值的字段
1. 用于处理 时间等组件的复杂数据的字段

