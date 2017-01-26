在1.4.1以后的版本，默认不支持async/await，需要用户手动加入，加入后会增加部分`dist/npm`目录下文件数量，方法如下：

* **确保已支持Promise**

参考[这里](https://github.com/wepyjs/wepy/wiki/wepy%E9%A1%B9%E7%9B%AE%E4%B8%AD%E4%BD%BF%E7%94%A8Promise)

* **进入项目根目录，安装runtime包**
```bash
npm install babel-runtime babel-plugin-transform-runtime --save
```
* **修改wepy.config.js加入runtime配置**
```javascript
        babel: {
            "presets": [
                "es2015",
                "stage-1"
            ],
            "plugins": [
                "transform-export-extensions",
                "syntax-export-extensions",
                "transform-runtime"
            ]
        }
```

* **重启编译**
```bash
wepy build --no-cache
```