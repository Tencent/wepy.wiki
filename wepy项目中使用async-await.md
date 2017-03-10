在1.4.1以后的版本，默认不支持async/await，需要用户手动加入，方法如下：


* **进入项目根目录，安装runtime包**
```bash
npm install wepy-async-function --save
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
                "syntax-export-extensions"
            ]
        }
```


* **在app.wpy中引入引入runtime包**
```
import Promise from 'wepy-async-function'; 
```

* **在app.wpy中使API promise化**
```
export default class extends wepy.app {

    constructor () {
        super();
        this.use('promisify');
    }

}
```

* **重启编译**
```bash
wepy build --no-cache
```