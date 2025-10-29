<template>
  <view class="list-item-demo">
    <view class="item-title" v-text="title"></view>
    <view class="item-subtitle" v-text="subtitle"></view>
    <uni-icons type="right" :color="arrow ? '#A0A0A0' : 'transparent'"></uni-icons>
  </view>
</template>

<script setup>
defineProps({
  title: {
    type: String,
    require: true
  },
  subtitle: {
    type: String,
    require: false,
    default: ''
  },
  arrow: {
    type: Boolean,
    default: true
  }
});
</script>

<style lang="scss">
.list-item-demo {
  display: flex;
  justify-content: start;
  align-items: center;
  background-color: white;
  padding: $oh-padding-normal 0rpx;
  margin: 0rpx $oh-padding-normal;
  border-bottom: 2rpx solid $oh-border-light;
  .item-title {
    flex: 1;
    font-weight: bold;
  }
  .item-subtitle {
    color: $oh-text-gray;
    font-size: $oh-font-size-medium;
    margin-right: 12rpx;
  }
  &:nth-last-child(1) {
    border: none;
  }
}
</style>