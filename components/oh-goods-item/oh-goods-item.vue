<template>
  <view class="goods-goods-demo">
    <image class="goods-image" src="@/static/logo.png" mode="widthFix"></image>
    <view class="goods-content">
      <view class="goods-title" v-text="title"></view>
      <view class="goods-price">
        <i>￥</i><span v-text="price"></span>
      </view>
    </view>
    <view class="goods-option">
      <view class="option-item">降价</view>
      <view class="option-item">编辑</view>
    </view>
  </view>
</template>

<script setup>
import { ref } from 'vue';

const title = ref('大学正版教材');
const price = ref('8.9');
</script>

<style lang="scss">
.goods-goods-demo {
  display: flex;
  flex-direction: row;
  margin-bottom: $oh-padding-normal;
  position: relative;
  padding-bottom: $oh-padding-normal;
  border-bottom: 2rpx solid $oh-border-light;
  .goods-image {
    width: $oh-image-small;
    height: $oh-image-small;
    margin-right: $oh-padding-normal;
  }
  .goods-content {
    .goods-title {
      font-size: $oh-font-size-normal;
      font-weight: bold;
    }
    .goods-price {
      color: $oh-goods-price-color;
      font-size: $oh-goods-price-font-size;
      font-weight: bold;
      i {
        font-size: 25rpx;
        font-style: normal;
      }
    }
  }
  .goods-option {
    position: absolute;
    right: 0;
    bottom: $oh-padding-normal;
    display: flex;
    .option-item {
      padding: 10rpx 20rpx;
      font-size: $oh-font-size-medium;
      // font-weight: bold;
      background-color: $oh-background-gray;
      margin-left: $oh-padding-small;
      border-radius: $oh-border-radius-normal;
    }
  }
}
</style>