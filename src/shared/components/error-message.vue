<template>
  <view v-if="visible" class="error-message">
    <view class="error-content">
      <uni-icons :type="iconType" size="60" :color="iconColor" />
      <text class="error-text">{{ displayText }}</text>
      <button v-if="retry" class="retry-button" @tap="$emit('retry')">
        <uni-icons type="refresh" size="16" color="#F7F3E8" />
        <text class="retry-text">重试</text>
      </button>
    </view>
  </view>
</template>

<script>
export default {
  name: 'ErrorMessage',
  props: {
    visible: {
      type: Boolean,
      default: true
    },
    type: {
      type: String,
      default: 'default',
      validator: (value) => ['default', 'network', 'data', 'permission'].includes(value)
    },
    text: {
      type: String,
      default: '加载失败'
    },
    /** 兼容历史调用方传入的 :message，优先级高于 text */
    message: {
      type: String,
      default: ''
    },
    retry: {
      type: Boolean,
      default: false
    }
  },
  emits: ['retry'],
  computed: {
    /** 优先展示 message，未传时回退到 text，兼容新旧两种用法 */
    displayText() {
      return this.message || this.text
    },
    iconType() {
      const icons = {
        default: 'info',
        network: 'wifi-off',
        data: 'info',
        permission: 'locked'
      }
      return icons[this.type] || 'info'
    },
    iconColor() {
      const colors = {
        default: '#B03A2E',
        network: '#2B2B28',
        data: '#B03A2E',
        permission: '#B03A2E'
      }
      return colors[this.type] || '#B03A2E'
    }
  }
}
</script>

<style scoped>
.error-message {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 60rpx 40rpx;
}

.error-content {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.error-text {
  margin-top: 20rpx;
  font-size: 28rpx;
  color: rgba(43, 43, 40, 0.55);
  text-align: center;
  letter-spacing: 2rpx;
}

.retry-button {
  display: flex;
  align-items: center;
  justify-content: center;
  margin-top: 30rpx;
  background-color: #B03A2E;
  color: #F7F3E8;
  border: none;
  border-radius: 2rpx;
  box-shadow: inset 0 0 0 2rpx rgba(247, 243, 232, 0.35);
  padding: 16rpx 40rpx;
  font-size: 28rpx;
  font-family: "Songti SC", "Noto Serif CJK SC", "Source Han Serif SC", "SimSun", serif;
  line-height: 1.5;
}

.retry-button::after {
  border: none;
}

.retry-text {
  margin-left: 8rpx;
  letter-spacing: 4rpx;
}
</style>
