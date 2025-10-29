<template>
  <view class="form-tips" :style="{ backgroundColor: background }">
    <uni-icons :type="icon" :color="color"></uni-icons>
    <span class="tip-content"><slot></slot></span>
  </view>
</template>

<script setup>
defineProps({
  icon: {
    type: String,
    require: false,
    default: 'info'
  },
  color: {
    type: String,
    require: false,
    default: 'orange'
  },
  background: {
    type: String,
    require: false,
    default: 'inherit'
  }
});
</script>

<style lang="scss">
.form-tips {
  display: flex;
  align-items: center;
  font-size: 24rpx;
  font-weight: bold;
  .tip-content {
    color: $oh-text-info;
    margin-left: 8rpx;
  }
}
</style>