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
  - `wrapper__nest`   true， 内容不包括 `wrapper__nest__B` 
  - `wrapper__nest__B`   true

```html
<view class="wrapper">
  <view> content outside template </view>
  <template name="wrapper__nest">
    <view>wrapper__nest</view>

    <template name="wrapper__nest__B">
      <view>wrapper__nest__B</view>
    </template>
  </template>
</view>
```

- template 中引用了 import 进来的 template
  - `import__nest` true  包含 `audio` 的内容
  - `import__nest__B` true

```html
<import src="./audio.wxml" />
<view class="import">
  <view>content outside template</view>
  <template name="import__nest">
    <view>import__nest</view>

    <template name="import__nest__B">
      <view>import__nest__B</view>
    </template>

    <template is="audio"></template>
  </template>
</view>
```

- template 中 include 了模板文件
  - `include__nest` true  包含 include 的内容
  - `include__nest__B` true

```html
<view class="include">
  <view>content outside template</view>
  <template name="include__nest">
    <view>include__nest</view>

    <template name="include__nest__B">
      <view>include__nest__B</view>
    </template>

    <include src="./audio.wxml"></include>
  </template>
</view>
```