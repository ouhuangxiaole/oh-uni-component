<template>
  <view class="tab-container">
    <!-- 导航栏 -->
    <view class="tab-nav-bar">
      <view class="tab-item" :class="{ actived: idx === value }" @click="$emit('change', idx)" v-for="item, idx in list">
        <span v-text="item"></span>
      </view>
    </view>
    <!-- 导航内容 自定义插槽 -->
    <view class="tab-content">
      <slot :name="`tab-${value}`"></slot>
    </view>
  </view>
</template>

<script setup>
defineProps({
  list: {
    type: Array,
    require: true
  },
  value: {
    type: Number,
    require: true,
    default: 0
  }
});
</script>

<style lang="scss" scoped>
.tab-container {
  padding: 0 $oh-padding-normal;
  background-color: $oh-background-normal;
  border-radius: $oh-border-radius-normal;
  .tab-nav-bar {
    display: flex;
    flex-direction: row;
    justify-content: left;
    overflow: scroll;
    .tab-item {
      word-break: keep-all;
      position: relative;
      padding: $oh-padding-normal 0;
      margin-right: $oh-padding-large;
      // background-color: pink;
    }
    .tab-item.actived {
      font-weight: bold;
      background: linear-gradient(
        to bottom,
        transparent 0%,
        transparent 55%,
        yellow 55%,
        yellow 70%,
        transparent 70%,
        transparent 100%
      );
    }
  }
}
</style>