<template>
  <view class="card-demo">
    <image class="goods-image" src="../../static/avatar.png" mode="widthFix"></image>
    <view class="goods-title">商品名称</view>
    <view class="goods-price">
      <span>￥</span>
      <span class="number">9.90</span>
    </view>
  </view>
</template>

<script setup>
  
</script>

<style lang="scss">
.card-demo {
  // background-color: pink;
  text-align: center;
  border-radius: 20rpx;
  overflow: hidden;
  box-shadow: 1px 1px 3px $oh-background-disabled;
  .goods-image {
    width: 100%;
  }
  .goods-title {
    padding-left: 10rpx;
    text-align: left;
  }
  .goods-price {
    padding-left: 10rpx;
    color: red;
    // background-color: skyblue;
    text-align: left;
    span {
      font-size: 24rpx;
    }
    .number {
      font-size: 36rpx;
    }
  }
}
</style>