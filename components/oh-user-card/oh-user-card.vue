<template>
  <view class="user-card-demo">
    <image class="card-image" :src="imageUrl"></image>
    <view class="card-content">
      <view class="card-title" v-text="title"></view>
      <view class="card-subtitle">
        <span v-text="subTitle"></span>
        <span class="status" v-if="status" :style="{ color: statuses[status].color }"> [{{ statuses[status].text }}]</span>
      </view>
    </view>
    <view class="card-arrow" @click="$emit('right-click')">
      <span class="text" v-text="rightText"></span>
      <uni-icons type="right" size="24rpx"></uni-icons>
    </view>
  </view>
</template>

<script setup>
  
const statuses = {
  accepted: { text: '审核通过', color: 'green' },
  pending: { text: '审核中', color: 'orange' },
  refused: { text: '审核未通过', color: 'red' },
  unexamined: { text: '暂未认证', color: 'gray' },
};
  
defineProps({
  imageUrl: {
    type: String,
    required: true,
  },
  title: {
    type: String,
    required: true,
  },
  subTitle: {
    type: String,
    default: ''
  },
  rightText: {
    type: String,
    default: ''
  },
  status: {
    type: String,
    default: ''
  }
});
</script>

<style lang="scss">
.user-card-demo {
  display: flex;
  padding: $oh-padding-large;
  align-items: center;
  background-color: white;
  border-radius: $oh-border-radius-normal;
  margin-bottom: $oh-padding-normal;
  .card-image {
    width: $oh-avatar-normal;
    height: $oh-avatar-normal;
    margin-right: $oh-padding-large;
    border-radius: $oh-avatar-radius;
  }
  .card-content {
    flex: 1;
    .card-title {
      font-size: $oh-font-size-normal;
      font-weight: bold;
      margin-bottom: 1rpx;
    }
    .card-subtitle {
      color: $oh-text-info;
      font-weight: bold;
      font-size: $oh-font-size-small;
    }
  }
  .card-arrow {
    color: $oh-text-info;
    font-size: $oh-font-size-small - 2;
    .text {
      margin-right: 10rpx;
    }
  }
}
</style>