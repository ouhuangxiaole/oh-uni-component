<template>
  <view class="chat-message-demo">
    <uni-dateformat 
      v-if="isShowTime"
      class="dateformat" 
      :date="datetime[1]" 
      :threshold="[60*1000, 24*3600*1000]"
      format="MM-dd hh:mm"
      locale='zh'
    ></uni-dateformat>
    <view class="message-common your-message" v-if="sender === SENDER_YOU">
      <image 
        class="user-avatar" 
        :src="avatar" 
        mode="widthFix"
      ></image>
      <view 
        class="text-message" 
        v-if="type === TYPE_TEXT" 
        v-text="text"
      ></view>
      <image 
        class="image-message" 
        v-else
        :src="url" mode="widthFix" 
        @click="$emit('image')"
      ></image>
    </view>
    <view class="message-common mine-message" v-else>
      <view class="text-message" v-if="type === TYPE_TEXT" v-text="text"></view>
      <image class="image-message" :src="url" mode="widthFix" v-else @click="$emit('image')"></image>
      <image class="user-avatar" :src="avatar" mode="widthFix"></image>
    </view>
  </view>
</template>

<script setup>
import { computed } from 'vue';
const TYPE_TEXT = 'text';
const TYPE_IMAGE = 'image';
const SENDER_SELF = 'me';
const SENDER_YOU = 'you';

const props = defineProps({
  avatar: {
    type: String,
    require: true,
  },
  type: {
    type: String,
    require: true,
  },
  sender: {
    type: String,
    require: true,
  },
  url: {
    type: String,
    require: true,
  },
  text: {
    type: String,
    require: true,
  },
  datetime: {
    type: Array,
    require: true,
  }
});

const isShowTime = computed(() => {
  const getTimestamp = (dateStr) => {
    if (typeof(dateStr) !== 'string') {
      // console.log(typeof(dateStr), dateStr);
      return dateStr;
    } 
    if (!dateStr.includes(' ')) {
      dateStr += ' 00:00:00';
    }
    const date = new Date(dateStr.replace(/-/g, '/'));
    return date.getTime();
  };
  const last = getTimestamp(props.datetime[0]);
  const now = getTimestamp(props.datetime[1]);
  return now - last >= 2*60*1000;
});
</script>

<style lang="scss" scoped>
.chat-message-demo {
  // 标准间隙
  $padding: 18rpx;
  $arrow-position: -2.4 * $padding;
  $max-width-text: 420rpx;
  $max-width-image: 300rpx;
  background-color: $oh-chat-backgorund;
  .dateformat {
    display: block;
    // background-color: pink;
    text-align: center;
    font-size: 24rpx;
    color: $oh-text-gray;
    margin-bottom: $padding;
  }
  .message-common {
    display: flex;
    flex-direction: row;
    margin-bottom: 1.5*$padding;
    .user-avatar {
      position: relative;
      width: $oh-avatar-small;
      height: $oh-avatar-small;
      border-radius: $oh-border-radius-normal;
      // overflow: visible;
      &::before {
        z-index: 0;
        $arrow-size: 28rpx;
        content: '';
        position: absolute;
        width: $arrow-size;
        height: $arrow-size;
        background-color: $oh-message-revi-bgc;
        top: 50%;
        transform-origin: center center;
        transform: translate(0, -50%) rotate(45deg);
      }
    }
    .text-message {
      padding: $padding;
      max-width: $max-width-text;
      height: fit-content;
      font-size: 30rpx;
      border-radius: $oh-border-radius-small;
    }
    .image-message {
      width: $max-width-image;
      max-width: $max-width-image;
      border-radius: $oh-border-radius-normal;
    }
  }
  .your-message {
    justify-content: start;
    .user-avatar {
      margin-right: $padding;
      &::before {
        right: $arrow-position;
        background-color: $oh-message-revi-bgc;
      }
    }
    .text-message {
      background-color: $oh-message-revi-bgc;
    }
  }
  .mine-message {
    justify-content: end;
    .user-avatar {
      margin-left: $padding;
      &::before {
        left: $arrow-position;
        background-color: $oh-message-send-bgc;
      }
    }
    .text-message {
      background-color: $oh-message-send-bgc;
    }
  }
}
</style>