`ion-badge`是含有数字或文本的徽标组件，会向用户传递数值，通常在`ion-item`中使用。

# 用法

```
  <ion-item>
      <ion-icon name="logo-twitter" item-start></ion-icon>
      Followers
      <ion-badge item-end>260k</ion-badge>
  </ion-item>

  <ion-item>
      <ion-icon name="logo-twitter" item-start></ion-icon>
      Followers
      <!-- 指定badge的颜色 -->
      <ion-badge item-start color="secondary">260k</ion-badge>
  </ion-item>
```

# 效果图
![](http://owik45kut.bkt.clouddn.com/ionic-badge-1.png)

# Sass Variables 
[查询地址](https://ionicframework.com/docs/api/components/badge/Badge/)