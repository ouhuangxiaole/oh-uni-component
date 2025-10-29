<template>
  <view class="chat-input-demo">
    <view class="input-area">
      <uni-icons type="image" size="60rpx"></uni-icons>
      <input 
        type="text" 
        ref="input"
        :value="value" 
        @input="$emit('input', $event.detail.value)"
        @confirm="sendMsg"
      >
      <uni-icons type="plus" size="60rpx"></uni-icons>
      <view 
        class="send-btn" 
        :class="{ disabled: !value.length }" 
        @click="sendMsg"
      >发送</view>
    </view>
    <view class="safe-empty" :style="{ height: safeHei }"></view>
  </view>
</template>

<script setup>
import { nextTick, ref } from 'vue';
const { safeAreaInsets } = uni.getSystemInfoSync();
const safeHei = safeAreaInsets.bottom + 'px';
// console.log(safeHei);

defineProps({
  value: {
    type: String,
    require: true,
    default: '',
  }
});

const input = ref(null);
const emit = defineEmits(['send']);
const sendMsg = () => {
  emit('send');
  nextTick(() => {
    console.log(input);
    input.value.focus();
  });
}
</script>

<style lang="scss">
.chat-input-demo {
  position: fixed;
  left: 0;
  bottom: 0;
  width: 100%;
  background-color: $oh-background-gray;
  .input-area {
    $padding: 16rpx;
    box-sizing: border-box;
    display: flex;
    justify-content: space-between;
    align-items: center;
    height: 100rpx;
    padding: 0 $padding;
    // outline: 4rpx solid $oh-border-light;
    input {
      flex: 1;
      height: 60%;
      padding-left: 0.5em;
      margin: 0 $padding;
      background-color: white;
      border-radius: 20rpx;
      font-weight: bold;
    }
    .send-btn {
      color: white;
      width: 110rpx;
      height: 60rpx;
      line-height: 60rpx;
      text-align: center;
      margin-left: $padding;
      transition: all 0.5s;
      background-color: $oh-message-send-btn;
      border-radius: 16rpx;
    }
    .send-btn.disabled {
      width: 0rpx;
      margin-left: 0rpx;
      opacity: 0;
      content: '';
    }
    
  }
  .safe-empty {
    // background-color: pink;
    width: 100%;
  }
}

</style>
