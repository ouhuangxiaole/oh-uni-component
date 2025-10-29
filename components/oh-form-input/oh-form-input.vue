<template>
  <view class="input-box-demo">
    <input 
      type="text"
      :value="value"
      :disabled="disabled"
      :class="{ disabled }"
      :style="{ fontSize }"
      @focus="actived = 1" 
      @blur="actived = 0" 
      @input="$emit('input', $event.detail.value)" 
    />
    <span 
      class="slider" 
      :class="{ actived: actived || value, disabled }"
    ></span>
    <span 
      class="placeholder" 
      v-text="placeholder" 
      :class="{ actived: actived || value, disabled }"
    ></span>
  </view>
</template>

<script setup>
import { ref } from 'vue';

const actived = ref(0);

defineProps({
  value: {
    type: String,
    required: true
  },
  placeholder: {
    type: String,
    default: ''
  },
  disabled: {
    type: Boolean,
    default: false
  },
  fontSize: {
    type: String,
    default: '32rpx'
  }
});
</script>

<style lang="scss" scoped>
.input-box-demo {
  position: relative;
  margin-bottom: $oh-padding-normal;
  width: 100%;
  height: 100rpx;
  // background-color: pink;
  box-sizing: border-box;
  border-bottom: 2px solid $oh-background-gray;
  input {
    width: 100%;
    box-sizing: border-box;
    position: absolute;
    bottom: 15%;
    // background-color: skyblue;
    padding-left: 0.5em;
    font-weight: bold;
    // background-color: pink;
  }
  input.disabled {
    color: $oh-text-disabled;
    cursor: not-allowed;
    background-color: inherit;
  }
  .slider {
    content: '';
    position: absolute;
    width: 0%;
    height: 4rpx;
    left: 0;
    top: 100%;
    background-color: $oh-border-primary;
    transition: all 0.5s;
  }
  .slider.actived {
    width: 100%;
  }
  .slider.disabled {
    height: 0;
    background-color: $oh-border-disabled;
  }
  .placeholder {
    position: absolute;
    left: 0.5em;
    top: 50%;
    color: black;
    font-weight: bold;
    transform: translateY(-50%);
    // background-color: pink;
    transition: all 0.5s;
    pointer-events: none;
  }
  .placeholder.actived {
    top: 0;
    font-size: 24rpx;
    color: $oh-text-primary;
  }
  .placeholder.disabled {
    color: $oh-text-disabled;
    background-color: inherit;
  }
}
</style>