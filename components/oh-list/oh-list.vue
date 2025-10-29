<template>
  <view class="list-demo">
    <view class="list-title" v-if="title" v-text="title"></view>
    <view class="list-content" :style="{ backgroundColor: bgColor }">
      <slot></slot>
    </view>
  </view>
</template>

<script setup>
defineProps({
  title: {
    type: String,
    require: false,
    default: ''
  },
  bgColor: {
    type: String,
    require: false,
    default: 'white'
  }
});
</script>

<style lang="scss">
.list-demo {
  background-color: inherit;
  margin-bottom: $oh-padding-normal;
  .list-title {
    padding-left: $oh-padding-normal;
    color: $oh-text-gray;
    font-size: $oh-font-size-medium;
    background-color: inherit;
    margin-bottom: 16rpx;
  }
  .list-content {
    overflow: hidden;
    border-radius: $oh-border-radius-normal;
  }
}
</style>