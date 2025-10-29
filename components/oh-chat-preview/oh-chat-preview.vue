<template>
  <view class="chat-preview-demo">
    <view class="preview-cover" v-if="imageUrl" @click="$emit('close')">
      <image class="preview-image" :src="imageUrl" mode="widthFix"></image>
    </view>
  </view>
</template>

<script setup>
defineProps({
  imageUrl: {
    type: String,
    require: true
  }
});
</script>

<style lang="scss" scoped>
.chat-preview-demo {
  .preview-cover {
    background-color: black;
    width: 100vw;
    height: 100vh;
    position: fixed;
    top: 0;
    z-index: 1;
    .preview-image {
      position: fixed;
      top: 50%;
      width: inherit;
      transform: translateY(-50%);
      z-index: 999;
    }
  }
}
</style>