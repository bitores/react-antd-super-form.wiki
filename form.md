在处理数据时, 我们经常要获取 form 对象来处理数据, 如
```js
{
  label: '下单时间',
  type: 'rangepicker',
  key: ',time', //
  placeholder: ['开始时间', '结束时间'],
  suffixIcon: <Icon type="clock-circle" />,
  showTime: true,
  separator: '至',
  style: {
    width: 400
  },
  onChange: (dates, datesString, form) => {
    console.log(dates, datesString, form)
    form.setFieldsValue({
      startTimeStr: _time(dates[0]),
      endTimeStr: _time(dates[1])
    })
  }
}
```
如上数据, 需要转化 组件中 时间格式为 后台需要的格式, 这时我们需要用到 form 来处理 表单域