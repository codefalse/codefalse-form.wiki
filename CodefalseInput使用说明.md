### 开始使用
```js
$('#codefalse-input').codefalseInput(options[, callback]);
```
- 参数配置(Options)
1. key-value分别对应搜索结果，key为选择某一项对应的值，value为搜索结果中一个或者多个字段组合的显示项，多个字段用separator分割。默认见下代码段。
2. ajax配置决定是否默认发送ajax请求数据，默认不发送ajax请求，只有配置url才会发送ajax请求。
```js
{
    placeholder: 'Please search...',
    key: 'id',
    value: ['name'],
    separator: '-',
    ajax: {
       type: 'GET',
       url: ''
    },
}
```
