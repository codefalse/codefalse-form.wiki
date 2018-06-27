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
- placeholder: string，输入框提示信息
- key: string，渲染数据有关，将渲染的数据中对应的字段值作为单选value
- value: array，渲染数据有关，将渲染的数据中对应的所有字段值作为单选的text
- separator: string, default: '-'，渲染数据有关，将配置value中所有字段值分割显示
- delay: number, default: 200, 单位毫秒，避免搜索文本输入时，input事件返回过于频繁导致的ajax请求频繁
- ajax: object，ajax请求有关参数
    1. type: string, default: 'GET'
    2. url: string，ajax请求路径，如果url没有配置，默认将不发送ajax请求。
- 配置示例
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
### 回调函数（callback）
回调函数返回文本输入框实时变化值。
### 使用方法
- init(): 默认执行初始化方法。无特殊需求避免显式调用
```js
$('#codefalse-input').codefalseInput(options[, callback]).init();
```
- adapter(array): 适配数据方法，如果自己请求数据，需要显式调用adapter方法渲染数据到组件，使用组件内部异步请求，无需调用。
```js
$('#codefalse-input').codefalseInput(options[, callback]).adapter([
  {id: 1, name: 'codefalseinput'}
]);
```
- reset([key, value])：重置codefalseInput文本输入搜索框和对应的隐藏值。
- show()：展示codefalseInput文本输入搜索框
- hide()：隐藏codefalseInput文本输入搜索框
### ChangeLog
[下载](https://github.com/codefalse/codefalse-form/releases)
- v1.2.0
1. 增加重置(reset),显示(show),隐藏(hide)方法
2. 修复文本框从有到无之后，不触发搜索框下值的回调函数
- v1.1.0
1. 支持点击Enter键，默认选择第一行
2. 优化文本输入请求，加入delay控制