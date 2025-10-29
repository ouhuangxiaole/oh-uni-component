<template>
  <view class="edit-area" @click="handleClick" :style="customStyle" :class="{ disabled }">
    <view class="item-label" v-text="title"></view>
    <view class="item-subtitle" v-text="subTitle"></view>

      <!-- 日期选择器 -->
      <uni-datetime-picker v-if="type === TYPE_DATE" type="date" :value="value" start="1990-01-01"
        end="2025-12-20" @change="$event && $emit('confirm', $event)" :disabled="disabled">
        <view class="item-content ellipsis" :class="{ highlight: !value }" v-text="value || placeholder"></view>
      </uni-datetime-picker>

      <!-- 数据选择器 -->
      <uni-data-picker v-else-if="type === TYPE_DATA_PICKER" :localdata="localdata" :popup-title="popupTitle"
        @change="$emit('confirm', $event)" :readonly="disabled">
        <view class="item-content ellipsis" :class="{ highlight: !value }" v-text="value || placeholder"></view>
      </uni-data-picker>

      <!-- 图片 -->
      <div class="item-content" v-else-if="type === TYPE_IMAGE">
        <image class="user-avatar" :src="imageUrl"></image>
      </div>
      <!-- 文本/默认显示 -->
      <view v-else class="item-content ellipsis" :class="{ highlight: !value }" v-text="value || placeholder"></view>
    <uni-icons type="right" color="#6B6E6E" size="24rpx"></uni-icons>
  </view>

  <!-- 选择器弹出层（仅 TYPE_SELECT 类型使用） -->
  <uni-popup v-if="type === TYPE_SELECT" ref="popup" background-color="#fff" border-radius="20rpx 20rpx 0 0">
    <oh-form-selected :options="options" :default="options.findIndex(m => m === value)" :title="popupTitle"
      @close="$refs.popup.close()" @confirm="$emit('confirm', $event)"></oh-form-selected>
  </uni-popup>
</template>

<script setup>
import { ref } from 'vue';

// 类型常量（集中定义）
const [TYPE_TEXT, TYPE_DATE, TYPE_SELECT, TYPE_DATA_PICKER, TYPE_IMAGE] = ['text', 'date', 'select', 'data-picker', 'image'];

// 弹出层引用
const popup = ref(null);

// 属性定义
const props = defineProps({
  type: {
    type: String,
    default: 'text'
  },
  title: {
    type: String,
    required: true
  },
  subTitle: {
    type: String,
    default: ''
  },
  value: {
    type: String,
    default: ''
  },
  imageUrl: {
    type: String,
    required: false
  },
  placeholder: {
    type: String,
    default: ''
  },
  options: {
    type: Array,
    default: () => []
  }, 
  localdata: {
    type: Array,
    default: () => []
  }, 
  popupTitle: {
    type: String,
    default: '请选择选项'
  },
  customStyle: {
    type: Object,
    default: () => {}
  },
  disabled: {
    type: Boolean,
    default: false
  }
});

// 事件声明
const emit = defineEmits(['click', 'confirm']);

const handleClick = (event) => {
  // 禁用点击 和日期 数据选择器
  if (props.disabled || [TYPE_DATE, TYPE_DATA_PICKER].includes(props.type)) 
    return;
  // console.log(111);
  // 打开选择器弹出层（仅 TYPE_SELECT 类型）
  if (props.type === TYPE_SELECT) {
    popup.value?.open('bottom');
  }
  emit('click');
  // console.log(props.type);
};

// 日期选择确认
const confirmDate = (birthdayVal) => {
  if (birthdayVal) emit('confirm', birthdayVal);
};
</script>

<style lang="scss" scoped>
.edit-area {
  display: flex;
  height: 108rpx;
  align-items: center;
  border-bottom: 1px solid $oh-border-normal;
  &:nth-last-child(1) {
    border: none;
  }
  .item-label {
    min-width: 64rpx;
  }
  .item-subtitle {
    min-width: 240rpx;
    margin-left: 15rpx;
    color: $oh-text-info;
    font-size: $oh-font-size-small;
  }
  .item-content {
    flex: 1;
    max-width: 280rpx;
    margin-right: 12rpx;
    text-align: right;
    // line-height: 1em;
    color: $oh-text-info;
    font-size: $oh-font-size-small;
    .user-avatar {
      text-align: right;
      // background-color: pink;
      width: $oh-avatar-small;
      height: $oh-avatar-small;
      border-radius: $oh-avatar-radius;
    }
  }
  .item-content.highlight {
    color: $oh-text-primary;
  }
}
.edit-area.disabled {
  pointer-events: none;
  background-color: inherit;
  .item-label,
  .item-content {
    color: $oh-text-disabled;
    background-color: inherit;
  }
}
</style>