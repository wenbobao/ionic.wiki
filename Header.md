## Header
`ion-header`组件是保存`ion-navbar`(导航栏)和`ion-toolbar`(工具栏)组件的父组件。需要注意的是，`ion-header`是页面的三个根元素之一。
## 用法
```
<ion-header>
   <!--导航栏组件-->
  <ion-navbar>
    <ion-buttons start>
      <button ion-button >
        <ion-icon name="menu"></ion-icon>
      </button>
    </ion-buttons>
    <ion-title>
      Ionic Blank
    </ion-title>
    <ion-buttons end>
      <button ion-button >
        <ion-icon name="menu"></ion-icon>
      </button>
    </ion-buttons>
  </ion-navbar>
  <!--工具栏组件-->
  <ion-toolbar>
    <ion-title>Subheader</ion-title>
  </ion-toolbar>
</ion-header>
```
## Sass Variables

[查询地址](https://ionicframework.com/docs/api/components/toolbar/Header/)