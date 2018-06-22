### 开始使用
```js
$('#codefalse-input').codefalseInput(options[, callback]);
```
使用示例：
```js
//初始化codefalse输入框
var codefalseInput = $('#codefalse-input').codefalseInput({
    placeholder: '请搜索',
    key: 'id',
    value: ['name']
}, function (text) {
    $.ajax({
        success: function(data){
            codefalseInput.adapter(data);
        }
    });
});
```
### 参数配置(Options)
Key|Value
-----
fsfas|fsfdsf
1. key-value分别对应搜索结果，key为选择某一项对应的值，value为搜索结果中一个或者多个字段组合的显示项，多个字段用separator分割。默认见下代码段。
2. ajax配置决定是否默认发送ajax请求数据，默认不发送ajax请求，只有配置url才会发送ajax请求。
```js
{
    placeholder: 'Please search...',
    key: 'id',
    value: ['name'],
    separator: '-',
    delay: 200,
    ajax: {
       type: 'GET',
       url: ''
    },
}
```
- 文本输入回调函数callback
回调函数返回文本输入框实时变化值。
- 初始化
初始化文本搜索输入组件默认不需要调用init方法。
```js
$('#codefalse-input').codefalseInput(options[, callback]).init();
```
- 组件适配器方法(adapter)
```js
$('#codefalse-input').codefalseInput(options[, callback]).adapter(data);
```
适配器是将数据渲染到组件选择列表，数据格式为：
```js
[
  {id: 1, name: 'codefalseinput'}
]
```