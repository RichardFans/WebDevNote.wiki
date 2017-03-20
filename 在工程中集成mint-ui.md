mint是一个基于vue2的ui库
中文文档位置[http://mint-ui.github.io/docs/#!/zh-cn2](http://mint-ui.github.io/docs/#!/zh-cn2),下面是实践过程：
  1. 安装mint到工程：
  `npm i mint-ui -S`
  2. 在main.js中导入mint ui的style:
  ```es6
    import Vue from 'vue'
    import 'mint-ui/lib/style.css'
    import App from './App.vue'
    new Vue({
      el: '#app',
      components: { App }，
      ...
    })
  ```

  3. 在需要使用mint组件的地方导入相应组件：
 ```es6
   <script>
    import {Toast} from 'mint-ui'  <---here
    
    export default {
      name: 'app',
      data () {
        return {count: 0, isRunning: false}
      },
      methods: {
        handle () {
          if (!this.isRunning) {
            setInterval(() => this.count++, 1000)
            this.isRunning = true
          }
        },
        toast () {
          Toast({
            message: '操作成功',
            iconClass: 'mintui mintui-success'
          })
        }
      }
    }
    </script>
 ```