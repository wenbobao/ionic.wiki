## ionic 安装

1. 确保安装了node.js, 版本号大于等于6.0, [下载地址](https://nodejs.org/zh-cn/download/)
2. 终端执行下面命令，安装 `ionic` 和 `cordova`： 
```
npm install -g ionic cordova
```
## iOS 环境
1. 确保安装了xcode 7.0 以上版本
2. 终端执行
```
 xcode-select --install
```
3. 安装ios-sim工具
```
npm install -g ios-sim
```
4. 安装ios-deploy工具
```
npm install -g ios-deploy
```
## 创建项目

1. 终端执行下面命令，创建项目：
```
 ionic start MyProject
```
注意： 执行上面的命令， 终端会提示让选择一个模版,如下：
* tabs : a simple 3 tab layout
* sidemenu: a layout with a swipable menu on the side
* blank: a bare starter with a single page
* super: starter project with over 14 ready to use page designs
* tutorial: a guided starter project

如果不指定模版直接执行 `ionic start MyProject`, 会默认使用 `tabs` 模板。

2. 在浏览器预览项目 
```
$ cd MyProject   // 进入到项目目录
$ ionic serve    // 启动项目
```

