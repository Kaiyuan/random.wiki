这是一个简单的 Roll 工具，随机出指定范围内的数字。

访问 https://kaiyuan.github.io/random/ 设置好相应数字后点击蓝色按钮「GO」唧会输出随机数字。随机出的数字会根据你点击「GO」的时间而保存到浏览器 localStorage 中，需要浏览过往结果只需点击顶部菜单中的「记录」即可显示。

同时你可以通过 GET 方式直接给页面设置相应的数字

```html
https://kaiyuan.github.io/random/?min=1&max=10&length=2&go=true
```

`min=1` 是最小值 <br>
`max=10` 是最大值<br>
`length=2` 是生成随机数的个数<br>
`go=true` 是设置是否立即生成随机数<br>