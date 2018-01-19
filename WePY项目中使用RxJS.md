因为RxJS中取global的方式在小程序中不兼容，参见[代码](https://github.com/ReactiveX/rxjs/blob/master/src/util/root.ts)
所以需要使用replace插件处理一下：

### 安装相关依赖

```
npm install wepy-async-function rxjs --save
```

### 添加replace插件处理

在wepy.config.js里加入以下代码
```
module.exports.plugins = module.exports.plugins || {};

module.exports.plugins.replace = {
  filter: /rxjs[\\\/]util[\\\/].*\.js$/,
  config: {
    find: 'require(\'./root.js\')',
    replace: '{root:require(\'./../../wepy-async-function/global.js\')}'
  }
};
```

### 使用

```
import rx from 'rxjs/Rx';
console.log(rx);
```

### 参考Issue

[#794](https://github.com/Tencent/wepy/issues/794)

[#308](https://github.com/Tencent/wepy/issues/308)