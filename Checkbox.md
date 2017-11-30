`ion-checkbox` 是一个选择组件。它可以作为一个单独的组件使用，也可以放在`ion-item`里面使用。

## 用法

```
  <ion-item>
    <ion-label>Followers</ion-label>
    <ion-checkbox disabled="true"></ion-checkbox>
  </ion-item>

  <ion-item>
    <ion-label>Followers</ion-label>
    <!-- checked -->
    <ion-checkbox checked="true"></ion-checkbox>
  </ion-item>

  <ion-item>
    <ion-label>Daenerys Targaryen</ion-label>
    <!-- 设置颜色 -->
    <ion-checkbox color="danger" checked="true"></ion-checkbox>
  </ion-item>
```

## 效果图

![](http://owik45kut.bkt.clouddn.com/ionic-checkbox-1.png)

## 属性

| 属性 | 类型 | 详解 |
| :-- | :-- | :-- |
| checked | boolean | 如果true，则选择元素。|

## Sass Variables
[查询地址](https://ionicframework.com/docs/api/components/checkbox/Checkbox/)