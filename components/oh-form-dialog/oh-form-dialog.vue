<template>
  <view class="form-dialog-demo">
    <uni-popup ref="popup" background-color="#fff" border-radius="20rpx" @change="onchange">
      <view class="dialog-container">
        <view class="dialog-title" v-text="title"></view>
        <view class="dialog-desc ellipsis" v-if="description" v-text="description"></view>
        <view class="dialog-option">
          <span>
            <oh-form-button text="取消" type="ordinary" @click="$emit('cancel')"/>
          </span>
          <span>
            <oh-form-button text="确认" @click="$emit('confirm')"/>
          </span>
        </view>
      </view>
    </uni-popup>
  </view>
</template>

<script setup>
import { ref, watch } from 'vue';

const props = defineProps({
  show: {
    type: Boolean,
    required: true,
    default: false
  },
  title: {
    type: String,
    required: true,
  },
  description: {
    type: String,
    required: false,
    default: ''
  },
});

const emit = defineEmits(['input']);
const onchange = (e) => {
  // console.log(e);
  if (!e.show) {
    // this.$emit('close')
    emit('update', false);
  }
}

const popup = ref(null);
watch(
  () => props.show, 
  (isVisible) => {
    if (isVisible) {
      popup.value.open('center');
    } else {
      popup.value.close();
  }
});
</script>

<style lang="scss">
.form-dialog-demo {
  .dialog-container {
    width: 660rpx;
    padding: $oh-padding-normal;
    box-sizing: border-box;
    .dialog-title {
      font-size: $oh-text-normal;
      font-weight: bold;
      text-align: center;
      margin-bottom: $oh-padding-small;
    }
    .dialog-desc {
      color: $oh-text-info;
      font-size: $oh-font-size-medium;
      text-align: center;
      margin-bottom: $oh-padding-small;
    }
    .dialog-option {
      display: flex;
      flex-direction: row;  
      justify-content: space-between;
      span {
        // background-color: pink;
        width: 46%;
      }
    }
  }
}
</style>