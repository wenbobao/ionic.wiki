# ion-toggle
`ion-toggle` 组件类似于iOS中的`UISwitch`, 是一个包含布尔值的输入组件。与`checkbox ` 一样允许用户打开或关闭设置。
属性 `value `, `disabled `, `checked `， `color` 可以控制其行为。
# 用法
```
  <ion-item>
    <ion-label>Followers</ion-label>
    <ion-toggle></ion-toggle>
  </ion-item>
  <ion-item>
    <ion-label>Followers</ion-label>
    <!-- 选中 -->
    <ion-toggle checked="true"></ion-toggle>
  </ion-item>
  <ion-item>
    <ion-label>Followers</ion-label>
    <!-- 禁用 -->
    <ion-toggle disabled="true"></ion-toggle>
  </ion-item>
```

# 效果图
![](http://owik45kut.bkt.clouddn.com/ionic-toggle-1.png)

# Sass Variables
[查询地址](https://ionicframework.com/docs/api/components/toggle/Toggle/)