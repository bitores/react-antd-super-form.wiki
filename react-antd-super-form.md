### install
```jsx
npm i --save react-antd-super-form
```

### 努力的方向
1. 0 样式
1. 尽量维持原 antd 组件属性命名,部分属性作变更(如, Button中type 因冲突变为 buttonType)

### 使用技巧
1. 通过设置 input hidden 隐藏域来新增属性
1. 通过属性中添加 ',' 英文逗号来屏蔽 此属性

### 布局
1. 优先级: visible > br >  group > render > type 
1. 事件注入,所有列表中的事件中新增加一个 form 参数, 如 onClick(e) => onClick(e, form) 完成对表单的控制