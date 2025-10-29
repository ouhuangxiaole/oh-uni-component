<template>
  <view class="message-demo">
    <image class="msg-avatar" :src="avatar"></image>
    <view class="msg-content" @click="toChat">
      <view class="msg-username" v-text="username"></view>
      <view class="msg-title ellipsis" v-text="title"></view>
      <uni-dateformat 
        :date="datetime"
        :threshold="[60*1000, 24*3600*1000]"
        format="yyyy-MM-dd"
        class="msg-time"
      ></uni-dateformat>
    </view>
    <!-- 数字角标 -->
    <uni-badge class="msg-badge" text="1" />
  </view>
</template>

<script setup>
  
const props = defineProps({
  avatar: {
    type: String,
    require: true,
    default: 'http://127.0.0.1:3000/images/avatar/6cf862e0-349e-47e7-8d28-37e196ccfb02-20250623171814.png'
  },
  username: {
    type: String,
    require: true
  },
  title: {
    type: String,
    require: true
  },
  datetime: {
    type: [String, Number],
    require: true,
    default: '2025-10-18'
  },
});

const toChat = () => {
  const info = JSON.stringify({
    contact: props.username,
    avatar: props.avatar
  });
  uni.navigateTo({
    url: `/pages/message/chatpage?userInfo=${info}`
  })
};
</script>

<style lang="scss" scoped>
.message-demo {
  display: flex;
  align-items: center;
  position: relative;
  $padding: 20rpx;
  .msg-avatar {
    width: $oh-avatar-medium;
    height: $oh-avatar-medium;
    margin-right: $padding;
    border-radius: $oh-avatar-radius;
    border: 2rpx solid $oh-border-light;
    // background-color: pink;
  }
  .msg-content {
    display: flex;
    flex-direction: column;
    flex: 1;
    padding: $padding 0;
    border-bottom: 1px solid #e5e5e5;
    .msg-username {
      font-weight: bold;
    }
    .msg-title {
      color: $oh-text-info;
      font-size: 24rpx;
    }
    .msg-time {
      color: $oh-text-info;
      font-size: 20rpx;
    }
  }
  .msg-badge {
    position: absolute;
    right: 10rpx;
    bottom: 20rpx;
  }
}
</style>