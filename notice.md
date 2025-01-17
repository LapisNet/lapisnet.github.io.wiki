# 注意事项
1. 本项目目前并未添加typescript支持, 请不要编写typescript脚本避免vite打包失败
2. 本项目支持scss, 请放心编写scss样式表
3. 如非必要, 请勿修改[`/vite.config.js`](https://github.com/LapisNet/lapis-net.top/blob/main/vite.config.js)和[`/src/index.js`](https://github.com/LapisNet/lapis-net.top/blob/main/src/index.js)
4. 如非必要, 请勿随意增添npm依赖项
5. 建议使用`yarn4.6.0+`作为npm包管理器
6. 由于本项目有vue路由器过渡动画  
   请确保你的vue文件中template标签只含有一个根元素,  
   如果你不确定是否只含有一个根元素请用`<div id="main"></div>`包裹你的模板(`<template></template>`)中的所有元素