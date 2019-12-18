# 微信小程序迁移360小程序测试场景

# template

#### Nest Template

- 纯多模板嵌套
  - `nest`      true
  - `nest__B`   true

```html
<template name="nest">
  <view>I am template nest</view>

  <template name="nest__B">
    <view>I am sub template in nest and named nest__B</view>
  </template>
</template>
```

- 外层包裹元素
  - ``   true
  - ``   true

```html
```