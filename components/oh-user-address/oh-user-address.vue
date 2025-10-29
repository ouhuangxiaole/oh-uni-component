<template>
  <view class="form-address-demo">
    <view class="unedit-area">
      <view class="reci-icon" v-text="recipient.slice(0, 1)"></view>
      <view class="address-content">
        <view class="reci-info">
          <span class="recipient" v-text="recipient"></span>
          <span class="reci-mobile" v-text="mobile"></span>
          <span class="default-icon" v-if="isDefault">默认</span>
        </view>
        <view class="address-detail" v-text="address"></view>
      </view>
      <uni-icons type="compose" color="#6B6E6E" @click="$emit('edit')"></uni-icons>
    </view>
    <view class="edit-area" :class="{ invisible: !isEdit }">
      <uni-data-checkbox multiple :value="isDefault ? [0] : []" :localdata="range" @change="$emit('change')"></uni-data-checkbox>
      <view class="delete-btn" @click="showDialog = true">
        <uni-icons type="trash" color="#6B6E6E"></uni-icons>
        <span>删除</span>
      </view>
    </view>
    <oh-form-dialog
      :show="showDialog"
      @update="showDialog = $event"
      title="确定要删除该地址吗？"
      :description="address"
      @cancel="showDialog = false"
      @confirm="showDialog = false; $emit('delete')"
    ></oh-form-dialog>
  </view>
</template>

<script setup>
import { ref } from 'vue';
const value = ref([]);
const range = [{"value": 0, "text": "默认收货地址"  }];
const showDialog = ref(false);

defineProps({
  recipient: {
    type: String,
    required: true,
  },
  mobile: {
    type: String,
    required: true,
  },
  address: {
    type: String,
    required: true,
  },
  isDefault: {
    type: Boolean,
    required: false,
    default: false
  },
  isEdit: {
    type: Boolean,
    required: false,
    default: false
  }
});
</script>

<style lang="scss">
.form-address-demo {
  padding: 0 $oh-padding-normal;
  background-color: $oh-background-normal;
  border-radius: $oh-border-radius-normal;
  margin-bottom: $oh-padding-small;
  // background-color: skyblue;
  .unedit-area {
    display: flex;
    flex-direction: row;
    align-items: center;
    // background-color: pink;
    padding: $oh-padding-small 0;
    .reci-icon {
      $icon-size: 65rpx;
      width: $icon-size;
      height: $icon-size;
      color: $oh-text-warning;
      text-align: center;
      font-weight: bold;
      line-height: $icon-size;
      background-color: $oh-background-warning;
      // background-color: black;
      border-radius: 50%;
      margin-right: $oh-padding-small;
    }
    .address-content {
      flex: 1;
      margin-right: $oh-padding-normal;
      .reci-info {
        display: flex;
        flex-direction: row;
        align-items: center;
        margin-bottom: 6rpx;
        .recipient {
          font-size: $oh-font-size-medium;
          font-weight: bold;
        }
        .reci-mobile {
          font-size: $oh-font-size-small;
          font-weight: bold;
          margin: 0 10rpx;
        }
        .default-icon {
          color: $oh-text-warning;
          font-size: 20rpx;
          padding: 0rpx 6rpx;
          border-radius: 8rpx;
          outline: 1rpx solid $oh-border-warning;
        }
      }
      .address-detail {
        color: $oh-text-info;
        font-size: $oh-font-size-small;
      }
    }
  }
  .edit-area {
    display: flex;
    flex-direction: row;
    justify-content: space-between;
    // background-color: khaki;
    border-top: 2rpx solid $oh-border-light;
    padding: 10rpx 0;
    transition: all 0.5s;
    .delete-btn {
      display: flex;
      align-items: center;
      span {
        color: $oh-text-info;
        font-size: $oh-font-size-small;
        line-height: $oh-font-size-small;
      }
    }
  }
  .edit-area.invisible {
    padding: 0;
    opacity: 0;
    height: 0;
    border: none;
    pointer-events: none;
  }
}
</style>