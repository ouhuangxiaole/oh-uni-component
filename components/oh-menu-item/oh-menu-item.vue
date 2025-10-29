<template>
  <view class="menu-item-demo">
    <uni-icons 
      size="70rpx"
      :custom-prefix="isUniIcon" 
      :type="icon" 
    ></uni-icons>
    <span class="menu-text" v-text="text"></span>
  </view>
</template>

<script setup>
import { computed } from 'vue';
  
const props = defineProps({
  text: {
    type: String,
    required: true,
  },
  icon: {
    type: String,
    required: true,
  }
});

// 判断是否为iconfont图标库
const isUniIcon = computed(() => {
  return props.icon.slice(0, 5) === 'icon-' ? 'iconfont' : '';
});
</script>

<style lang="scss" scoped>
.menu-item-demo {
  display: flex;
  flex-direction: column;
  align-items: center;
  cursor: pointer;
  // background-color: pink;
  .menu-text {
    font-size: $oh-font-size-small;
    font-weight: bold;
    margin-top: 6rpx;
  }
}
</style>