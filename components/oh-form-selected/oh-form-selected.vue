<template>
  <view class="selected-box">
    <view class="selected-title">请选择你的性别</view>
    <uni-icons type="closeempty" class="selected-close" size="40rpx" color="#737987" @click="$emit('close')"></uni-icons>
    <view class="selected-options">
      <span 
        class="option-item"
        v-for="txt, idx in options"
        v-text="txt"
        :class="{ actived: idx === current }"
        @click="current = idx"
      ></span>
    </view>
    <oh-form-button
      text="确认" 
      @click="confirm"
      :disabled="current === -1"
      :style="{ margin: '40rpx 30rpx'}"
    ></oh-form-button>
  </view>
</template>

<script setup>
import { ref } from 'vue';

const props = defineProps({
  title: {
    type: String,
    required: true
  },
  options: {
    type: Array,
    required: true
  },
  default: {
    type: Number,
    required: false,
    default: -1
  }
});

const current = ref(props.default);

const emit = defineEmits(['close', 'confirm']);
const confirm = () => {
  // console.log(current.value);
  emit('close');
  emit('confirm', props.options[current.value]);
};
</script>

<style lang="scss" scoped>
.selected-box {
  padding-top: 30rpx;
  position: relative;
  .selected-title {
    text-align: center;
    font-size: 30rpx;
    font-weight: bold;
  }
  .selected-close {
    position: absolute;
    font-size: 40rpx;
    top: 40rpx;
    right: 40rpx;
  }
  .selected-options {
    margin-top: $oh-padding-small;
    border-bottom: 2rpx solid $oh-border-light;
    .option-item {
      display: block;
      padding: $oh-padding-normal;
      color: $oh-text-gray;
      text-align: center;
      transition: all 0.5s;
      // background-color: pink;
    }
    .option-item.actived {
      // font-size: 40rpx;
      color: black;
      font-weight: bold;
    }
  }
}
</style>