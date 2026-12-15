<template>
  <view class="exit-button-wrap">
    <button class="exit-button" @tap="handleExit">
      <uni-icons type="back" size="16" color="#F7F3E8" />
      <text class="exit-text">{{ text }}</text>
    </button>
  </view>
</template>

<script>
export default {
  name: 'ExitButton',
  props: {
    text: {
      type: String,
      default: '返回首页'
    },
    url: {
      type: String,
      default: '/pages/index/index'
    },
    action: {
      type: String,
      default: 'switchTab',
      validator: (value) => ['switchTab', 'reLaunch', 'navigateBack'].includes(value)
    }
  },
  methods: {
    handleExit() {
      if (this.action === 'navigateBack') {
        uni.navigateBack()
      } else if (this.action === 'reLaunch') {
        uni.reLaunch({ url: this.url })
      } else {
        uni.switchTab({ url: this.url })
      }
    }
  }
}
</script>

<style scoped>
.exit-button-wrap {
  display: flex;
  justify-content: center;
  padding: 20rpx;
}

.exit-button {
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: #B03A2E;
  color: #F7F3E8;
  border: none;
  border-radius: 2rpx;
  box-shadow: inset 0 0 0 2rpx rgba(247, 243, 232, 0.35);
  padding: 16rpx 32rpx;
  font-size: 28rpx;
  font-family: "Songti SC", "Noto Serif CJK SC", "Source Han Serif SC", "SimSun", serif;
  line-height: 1.5;
}

.exit-button::after {
  border: none;
}

.exit-text {
  margin-left: 8rpx;
  letter-spacing: 4rpx;
}
</style>
