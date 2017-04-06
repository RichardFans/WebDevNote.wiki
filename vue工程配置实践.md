
  **注意** :vue-loader 2017-03-22号发布了11.2.0版导致:
  `Syntax Error: Unexpected token {`
  [https://github.com/vuejs-templates/webpack/issues/619](https://github.com/vuejs-templates/webpack/issues/619)
通过安装并使用node v6.10.1可以解决!(好吧,咱们现在就用v6.10.1,一开始就用!):
```
nvm install v6.10.1
nvm use v6.10.1
```

1. 安装vue-cli命令：
   npm install -g vue-cli
  * vue-cli仓库地址
  [https://github.com/vuejs/vue-cli](https://github.com/vuejs/vue-cli)

2. 创建工程：

  * 创建工程模板命令：
    `vue init <template-name> <project-name>`

  * 实际使用这个命令创建my-project工程：
```
vue init webpack my-project
cd my-project
npm install --registry=https://registry.npm.taobao.org (vux插件说直接用cnpm会有问题)
```

  * 工程模板使用说明见：
  [http://vuejs-templates.github.io/webpack/](http://vuejs-templates.github.io/webpack/)

  * FileWatcher for WebStorm:
    `npm install -g babel-cli`

  * for Error: Couldn't find preset "es2015" relative to directory "src":
    `npm install --save-dev  babel-preset-es2015`

  * vue-loader使用文档：
    http://vue-loader.vuejs.org/en/

  * 设置WebStorm不检查分号(vue js代码风格是不用分号)：
    http://stackoverflow.com/questions/31583771/how-to-disable-webstorm-semicolon-check-in-node-js


3. 测试：
  * 工程中的karma配置：
  [http://vuejs-templates.github.io/webpack/unit.html](http://vuejs-templates.github.io/webpack/unit.html)
  * vue2.0单元测试代码编写：
  [https://vuejs.org/v2/guide/unit-testing.html](https://vuejs.org/v2/guide/unit-testing.html#Simple-Assertions)
4. 测试原理相关文章：
  * [对更多的「端到端测试」说不 | Google Testing Blog](http://article.yeeyan.org/view/66324/453360)
  * [Testing with Mocks](http://vue-loader.vuejs.org/en/workflow/testing-with-mocks.html)
5. 开发时API代理设置
  [http://vuejs-templates.github.io/webpack/proxy.html](http://vuejs-templates.github.io/webpack/proxy.html)
6. 部署时与后端集成
  [http://vuejs-templates.github.io/webpack/backend.html](http://vuejs-templates.github.io/webpack/backend.html)
