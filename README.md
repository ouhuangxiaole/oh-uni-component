# oh-uni-components

## 说明

组件需要用到 `uni-ui`​ 的组件，可以通过如下的命令在 `uniapp`​ 项目下安装，项目所有的基本的 `scss`​ 变量在 `uni.scss`​ 文件下，

​`uni-app`​ 组件库官网：[https://uniapp.dcloud.net.cn/component/uniui/quickstart.html](https://uniapp.dcloud.net.cn/component/uniui/quickstart.html)

​`vue-cli`​ 项目请先安装 sass 及 sass-loader，如在 HBuliderX 中使用，可跳过此步。

- 安装 sass

```text
 npm i sass -D   或   yarn add sass -D  
```

- 安装 sass-loader

```text
npm i sass-loader@10.1.1 -D   或   yarn add sass-loader@10.1.1 -D
```

- 安装 **uni-ui**

```text
npm i @dcloudio/uni-ui   或   yarn add @dcloudio/uni-ui
```

## oh-form-button

### 基本使用

在 `template` 中使用组件，按钮无 `margin`，宽为父元素的100%，如需可传入 `style` 属性

```html
<view class="option-box">
  <oh-form-button
    type="error"
    text="删除"
    @click="confirmDelete"
    :style="{ margin: '20rpx 30rpx' }"
  ></oh-form-button>
  <oh-form-button 
    text="保存"
    :disabled="disabled"
    @click="confirmSave"
  ></oh-form-button>
</view>
```

### 属性 / 方法

#### button Props

|属性名|类型|默认值|备注|
| :--------: | ---------| ---------| -----------------------------------------------------------------------------------------------------|
|text|String|-|按钮的文本|
|type|String|primary|颜色类型，可选值：primary（蓝色）、success（绿色）、warning(橘黄色)、error(红色) 、ordinary（灰色）|
|disabled|Boolean|false|按钮是否可点、会应用disabled样式且禁用点击事件|

#### button Events

|事件名称|事件说明|返回参数|
| -----------------| ----------------------------------| ----------|
|@disabled-click|当参数disabled为true时点击时触发|-|

## oh-form-editor

### 说明

快速构建一个编辑用户信息的表单，拥有基本信息选择，例如编辑文本，显示图片/头像，下拉框选择器，数据级联选择器，日期选择器；

### 基本使用

在 `template`​ 中使用组件

```html
<view class="form-list">
  <oh-form-editor
    title="昵称"
    :value="username"
    @click=""
  ></oh-form-editor>
  <oh-form-editor
    title="头像"
    type="image"
    :imageUrl="avatar"
    @click="uploadAvatar"
  ></oh-form-editor>
  <oh-form-editor
    title="院校"
    sub-title="发现校友"
    :value="college"
    placeholder="去认证"
    @click=""
  ></oh-form-editor>
  <oh-form-editor
    title="简介"
    sub-title="让更多人了解你"
    :value="synopsis"
    placeholder="空空如也"
    @click=""
  ></oh-form-editor>
  <oh-form-editor
    title="性别"
    sub-title="个性化推荐"
    type="select"
    :options="['男', '女', '保密']"
    :value="gender"
    placeholder="去选择"
    popup-title="请选择你的性别"
    @confirm="confirmGender"
  ></oh-form-editor>
  <oh-form-editor
    title="生日"
    sub-title="生日当天送你生日祝福"
    type="date"
    placeholder="去选择"
    :value="birthday"
    @confirm="confirmBirthday"
  ></oh-form-editor>
  <oh-form-editor
    title="芝麻信用"
    value="信用良好"
  ></oh-form-editor>
  <oh-form-editor
    title="家乡"
    sub-title="发现同乡"
    type="data-picker"
    placeholder="去选择"
    popup-title="请选择城市"
    :value="hometown"
    :localdata="regionData"
    @confirm=""
  ></oh-form-editor>
</view>
```

### 属性 / 方法

#### editor Props

|属性名|类型|默认值|备注|
| -------------| ---------| --------| ----------------------------------------------------------------------------------|
|type|String|'text'|表单编辑组件的类型，可选值：text、image、date、select、data-picker|
|title|String|-|组件的标题|
|sub-title|String|-|组件的副标题|
|value|String|-|表单右侧显示的文本|
|placeholder|String|-|当value为空时的占位符，类型为image时候无效|
|image-url|String|-|当类型为image时必传，右侧显示的图片|
|options|Array|-|当类型为select时必传，为select下拉框的选项|
|popup-title|String|-|当类型为select时必传，select弹窗的标题|
|localdata|Array|-|当类型为data-picker时必传，格式参考uniapp官网的<uni-data-picker>组件参数，链接：[https://uniapp.dcloud.net.cn/component/uniui/uni-data-picker.html#datapicker-props](https://uniapp.dcloud.net.cn/component/uniui/uni-data-picker.html#datapicker-props)|
|disabled|Boolean|false|表单是否可点|

#### editor Events

|事件名称|事件说明|返回参数|
| ----------| -------------------------------------------------| -----------------------------------------------------------------------------------------------------------------------|
|@confirm|类型为select、date、data-picker时，触发确认选择|select返回options中的值，date返回日期字符串，例如'2025-10-15'，date-picker返回对象：{detail: {value}}，详情参见链接：[https://uniapp.dcloud.net.cn/component/uniui/uni-data-picker.html#datapicker-props](https://uniapp.dcloud.net.cn/component/uniui/uni-data-picker.html#datapicker-props)|

## oh-form-dialog

### 基本使用

在 `template` 中使用组件

```html
<view class="dialog-box">
  <oh-form-dialog
    :show="showDialog"
    @update="showDialog = $event"
    title="确定要删除该地址吗？"
    :description="address"
    @cancel="showDialog = false"
    @confirm="showDialog = false; $emit('delete')"
  ></oh-form-dialog>
</view>
```

### 属性 / 方法

#### dialog Props

|属性名|类型|默认值|备注|
| -----------| -------| ------| -----------------|
|show|Boolean|false|是否打开弹窗|
|title|String|-|弹窗的标题|
|description|String|-|弹窗的描述/副标题|

#### dialog Events

|事件名称|事件说明|返回参数|
| ----------| ------------------------------| ------------|
|@confirm|点击确认按钮|-|
|@cancel|点击取消按钮或点击背景时触发|-|
|@update|弹窗打开、关闭状态改变|true/false|

## oh-form-input

### 基本使用

在 `template`​ 中使用组件

```html
<view class="form">
  <oh-form-input
    :value="studentId"
    @input="studentId = $event"
    placeholder="账号"
    :disabled="inputDisabled"
  ></oh-form-input>
  <oh-form-input
    :value="studentName"
    @input="studentName = $event"
    placeholder="密码"
    :disabled="inputDisabled"
  ></oh-form-input>
</view>
```

### 属性 / 方法

#### input Props

|属性名|类型|默认值|备注|
| -------------| ---------| ---------| ----------------------------------------------------|
|value|String|-|表单文本|
|placeholder|String|-|表单占位符|
|font-size|String|'32rpx'|value 以及 placeholder 的文字大小|
|disabled|Boolean|false|表单是否可输入、会应用 disabled 样式且禁用点击事件|

#### input Events

|事件名称|事件说明|返回参数|
| ----------| ----------------| ----------------|
|@input|文本改变时触发|当前输入框的值|

## oh-form-selectd

### 基本使用

在 `template`​ 中使用组件，配合 `uni-popup`​ 使用，参考：[https://uniapp.dcloud.net.cn/component/uniui/uni-popup.html](https://uniapp.dcloud.net.cn/component/uniui/uni-popup.html)

```html
<view class="form">
  <uni-popup background-color="#fff" border-radius="20rpx 20rpx 0 0">
    <oh-form-selected 
	  title="请选择你的性别"
	  :options="['男', '女', '保密']" 
	  :default="2" 
      @close="$refs.popup.close()" 
	  @confirm=""
    ></oh-form-selected>
  </uni-popup>
</view>

<script setup>
import { ref } from 'vue';

// 打开弹窗
const popup = ref(null);
popup.value.open('bottom');
</script>
```

### 属性 / 方法

#### selectd Props

|属性名|类型|默认值|备注|
| ---------| --------| --------| ----------------|
|title|String|-|弹窗的标题|
|options|Array|-|选项列表|
|default|Number|-1|默认选项的下标|

#### selectd Events

|事件名称|事件说明|返回参数|
| ----------| ----------------------------| ---------------------|
|@close|点击关闭按钮或点击背景触发|当前输入框的值|
|@confirm|点击确认按钮时候触发|选择options选项的值|

## oh-form-tips

### 基本语法

在 `template`​ 中使用组件

```html
<view class="tips-demo">
  <oh-form-tips color="red" background="white">谨记任何脱离平台或联系客服交费的都是诈骗行为！！！</oh-form-tips>
</view>

<script setup>
import { ref } from 'vue';

// 打开弹窗
const popup = ref(null);
popup.value.open('bottom');
</script>
```

### 属性 / 方法

#### tips Props

|属性名|类型|默认值|备注|
| ------------| --------| -----------| --------------------------------------------------|
|icon|String|'info'|提示的图标，默认为uni-ui的 info 图标，详细参见：[https://uniapp.dcloud.net.cn/component/uniui/uni-icons.html](https://uniapp.dcloud.net.cn/component/uniui/uni-icons.html)|
|color|String|'orange'|图标的颜色|
|background|String|'inherit'|背景颜色|

‍
