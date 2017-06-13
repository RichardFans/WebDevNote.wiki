## 新的工程架构说明
新的工程架构主要有以下改进:
1. 前/后端完全分离,新的前端代码会放到clients目录中,完全独立于laravel工程.
这就为以后使用Vue等前端框架提供了可能.
2. 调试时更新速度极大提升(从30s以上到2s以内)
3. 前端调试支持热加载(不再需要手动刷新,不再需要整体编译后加载)
4. 调整了git架构,不再分出主分支和开发分支.这次不再只有我能传代码了!

### clients
存放前端代码,其中main为oa核心功能代码,vendor是资产管理系统厂家代码.

建议以后将所有独立于oa的小程序都在这里建立工程,并推荐用Vue实现(特别是移动端或微信端),
参考华西微家.

#### main工程
clients目录下的main中存放的是oa前端代码,也是目前最新的工程结构,以此为例说明目前我们推荐
的angular工程架构:
* gulp: 该目录下存放工程编译所有控制代码,主要是两个gulp任务,serve用于调试,build用于
发布时构建.其中conf.js中存放着相关配置项,例如用来指定发布目录的conf.paths.dest.

* src: 存放项目源代码
  * app: 核心代码,包括js和html
  * assets: 主要资源文件,这些文件在build构建后,拷贝到conf.paths.dest配置项指定的目录中.
    * less: 用于存放全局less样式,放在这里面的文件不会直接(会先编译)拷贝到
    conf.paths.dest中.
  
  * mod: 系统模块
  
建议node版本:6


### 如何让main工程能够正常调试?
新的前端框架支持热加载调试,但还是需要对源码做一定的调整,不过大家不用担心,你只需要
做最小限度的调整即可.方法如下:

1. 要想正常调试,需要在模块的module注册文件中加入类似下面的语句
```angularjs
  angular.module('c').requires.push('consumable');
``` 
2. 将模块中对模块的懒加载由
```angular2html
  oc-lazy-load="['/ocLazyLoad/mod/consumable.js']"
```
  改为
```angular2html
  oc-load="['/ocLazyLoad/mod/consumable.js']"
```

3. 要想热加载mod中的控制器,请命名为xx.ctrl.js(即以.ctrl.js为后缀)

说明:如果你暂不调试某个模块,可以保留原来的写法,只是调试会用不起, 不会影响发布!

### QA
1. Q:调试时,我发现某些html模板加载不了,在控制台有如下打印信息:
```
Template for directive 'xxx' must have exactly one root element.
```
请问我该怎么办?

A: 可以看看这段对话:
[gitter](https://gitter.im/tfoxy/bs-injular)
出现这个问题的原因是热加载插件bs-injular会在html模板外面裹上两句话,但如果
directive设置了replace:true,就会导致template没有唯一跟元素,从而使得directive
编译失败.
解决办法分两种情况:
  * 针对自定义的directive: 将`replace: true`去掉.
  * 针对第三方插件: 可以排除对相应模板的热加载, 方法是让模板名称以`_`开头.
  例如将`templates/dp_no_clear_btn.html`改为`templates/dp_no_clear_btn.html`
