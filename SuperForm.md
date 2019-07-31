# SuperForm

入口文件, 结合了 Form + Table|List 两个组件, 后台管理系统中常见搜索后展示表格或列表数据页面 进行实现, 对提高开发效率和实现自动化后台实现提供了组件支撑

### 使用
```jsx
import SuperForm from 'react-antd-super-form';
```
### 字段配置
```jsx
<SuperForm
  type="table|list" //default table
  search={
   {
    // Form 布局
    layout: 'horizontal'|'vertical'|'inline',
    // Form 样式
    formLayout: {
      labelCol: { span: 2 },
      wrapperCol: { span: 14 },
    },
    // Form 表单组件配置
    data:[]
    //
    data: form=>[]
   }
  }
  table={
  {
    // 扩展属性
    // 是否开始时进行 action 进行调用
    isInit: false,
    // 数据请求的处理函数
    action: func,
    // 接口数据 返回值 res 与 组件内字段完成 映射, list 为数据数组, total 为 数据量, status 为接口是否正常
    valueMap : (res) => {
        return {
          status: true,
          list: res.entry,
          total: res.totalRecordSize
        }
      },
     // 分页请求字段重命名[可选]
     pageName : "",
     pageSizeName: "",
     // 附加参数
     extraParams:()=>{},
    // 初始化数据量[可选]
    total:0,
    // 初始化数据[可选]
    dataSource:[],
    // antd Table 固有属性
    ...props
  }
}
/>
```