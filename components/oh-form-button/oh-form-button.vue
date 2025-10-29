<template>
  <view 
    class="form-buttom-demo"
    :class="[ type, disabled ? 'disabled' : '']"
    :style="customStyle"
    v-text="text"
  ></view>
</template>

<script setup>
defineProps({
  text: {
    type: String,
    required: false,
    default: '确认'
  },
  disabled: {
    type: Boolean,
    required: false,
    default: false
  },
  customStyle: {
    type: Object,
    required: false,
    default() {
      return {};
    }
  },
  type: {
    type: String,
    required: false,
    default: 'primary'
  }
});
</script>

<style lang="scss">
.form-buttom-demo {
  height: 80rpx;
  text-align: center;
  line-height: 80rpx;
  font-weight: bold;
  border-radius: 200rpx;
  transition: all 0.2s ease;
  &:active {
    transform: scale(0.95); 
    opacity: $oh-opacity-disabled; 
    // background-color: #40A9FF;
  }
}
.primary {
  color: white;
  background-color: $oh-background-primary;
}
.warning {
  color: $oh-text-warning;
  background-color: $oh-background-warning;
}
.ordinary {
  color: black;
  background-color: $oh-background-gray;
}
.success {
  color: white;
  background-color: $oh-background-success;
}
.error {
  color: white;
  background-color: $oh-background-error;
}
.disabled {
  pointer-events: none;
  color: $oh-text-disabled;
  opacity: $oh-opacity-disabled;
  background-color: $oh-background-disabled;
}
</style>