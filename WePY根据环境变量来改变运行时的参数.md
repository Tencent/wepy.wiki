在`package.json`中使用`script`字段，配置环境变量，可以通过不通编译命令打包代码至不同环境，如：

```
  "scripts": {
    "build": "cross-env NODE_ENV=production wepy build --no-cache",
    "dev": "cross-env NODE_ENV=development wepy build --watch"
  },
```

因此，在使用`npm run dev` 或者 `npm run build`时，在`wepy.config.js`中可以通过`process.env.NODE_ENV`拿到不同的环境变量值。

接下来就介绍两种方法，如何通过这个环境变量值去改变小程序运行时的参数。

## 1. 使用`appConfig`字段

这个字段是在会编译时编译进小程序代码里的
在`wepy.config.js`中加入这个字段：

```
appConfig: {
   baseUrl: process.env.NODE_ENV === 'production' ? 'https://api.a.com/' : 'https://api.a.com/dev/
}
```

代码中直接使用这个字段：

```
import wepy from 'wepy';

wepy.request({url: wepy.$appConfig.baseUrl + 'get/1'});
```


## 2. 使用 `wepy-plugin-replace` 去实现

在`wepy.config.js`配置replace插件：

```
plugins = {
   'replace': {
        filter: /*\.js$/g,
        config: {
            find: /__BASE_URL__/g
            replace: process.env.NODE_ENV === 'production' ? 'https://api.a.com/' : 'https://api.a.com/dev/
        }
   }
}
```


在代码里直接使用 __BASE_URL__， 编译后就会被替换掉了。

```
import wepy from 'wepy';

wepy.request({url: __BASE_URL__ + 'get/1'});
```