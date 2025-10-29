<template>
  <view class="menu-demo" :style="{ backgroundColor: bgColor }">
    <div class="menu-title" v-if="title" v-text="title"></div>
    <div class="menu-content" :style="{ gridTemplateColumns: `repeat(${column}, 2fr)` }">
      <slot></slot>
    </div>
  </view>
</template>

<script setup>
defineProps({
  title: {
    type: String,
    required: false,
    default: ''
  },
  column: {
    type: [Number, String],
    required: false,
    default: 5
  },
  bgColor: {
    type: String,
    required: false,
    default: 'white'
  }
});
</script>

<style lang="scss" scoped>
.menu-demo {
  padding: $oh-padding-normal;
  border-radius: $oh-border-radius-normal;
  .menu-title {
    font-size: $oh-font-size-medium;
    line-height: $oh-font-size-medium;
    font-weight: bold;
    // background-color: pink;
    margin-bottom: $oh-padding-normal;
  }
  .menu-content {
    display: grid;
    // background-color: skyblue;
    grid-template-columns: repeat(5, 2fr);
    gap: $oh-padding-normal;
  }
}
</style>