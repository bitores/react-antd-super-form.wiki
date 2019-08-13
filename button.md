```js
{
    text: '搜索',
    buttonType: 'primary',
    type: "button",
    onClick: (e, form)=>{
        console.log('在 search 之前执行')
    },
    bindSearch: true
}
```
1. type 按钮类型 
1. text 按钮文案 
1. bindSearch 是否绑定搜索 
1. buttonType 按钮样式类型
1. onClick 按钮点击事件
1. 按钮其它事件 同 antd