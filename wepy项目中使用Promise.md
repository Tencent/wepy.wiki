在1.4.1以下版本，wepy生成的项目默认都会加入promise polyfill。

在1.4.1以后的版本，需要用户手动加入，具体方法如下：

* **进入项目根目录，安装polyfill**
```bash
npm install promise-polyfill --save
```

* **在app.wpy中引入polyfill**
```javascript
import Promise from 'promise-polyfill'; 
```

* **在app.wpy中使API promise化**
```javascript
export default class extends wepy.app {

    constructor () {
        super();
        this.use('promisify');
    }

}
```