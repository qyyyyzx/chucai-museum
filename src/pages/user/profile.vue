<template>
  <view class="page">
    <!-- 墨线压顶 -->
    <view class="ink-bar"></view>

    <!-- 头像 + 只读信息区：册页白卡 -->
    <view class="profile-card">
      <view class="avatar-wrap">
        <image
          v-if="user.avatar"
          :src="user.avatar"
          class="avatar-img"
          mode="aspectFill"
        />
        <view v-else class="avatar-placeholder">
          <text v-if="user.nickname" class="avatar-letter">{{ user.nickname.charAt(0) }}</text>
          <view v-else class="avatar-figure">
            <view class="avatar-figure-head"></view>
            <view class="avatar-figure-shoulder"></view>
          </view>
        </view>
      </view>
      <text class="header-nickname">{{ user.nickname || '游客' }}</text>
      <view class="header-gold-line"></view>
      <text v-if="isLoggedIn && user.openid" class="header-meta">openid：{{ user.openid }}</text>
      <text v-if="isLoggedIn && user.createdAt" class="header-meta">注册时间：{{ formatDate(user.createdAt) }}</text>
      <text v-if="!isLoggedIn" class="hint-text">填写昵称后保存即可完成首次登录</text>
    </view>

    <!-- 编辑区：册页白卡 -->
    <view class="section">
      <view class="field-block">
        <text class="field-label">昵称</text>
        <uni-easyinput
          v-model="editNickname"
          placeholder="请输入昵称"
          :maxlength="20"
        />
      </view>
      <view class="field-block">
        <text class="field-label">头像 URL</text>
        <uni-easyinput
          v-model="editAvatar"
          placeholder="请输入头像图片 URL（选填）"
          :maxlength="500"
        />
      </view>
    </view>

    <!-- 保存按钮：朱红底白字 -->
    <view class="btn-wrap">
      <button class="save-btn" :loading="isSaving" @tap="handleSave">
        保存
      </button>
    </view>

    <!-- 退出登录按钮：已登录才显示 -->
    <view v-if="isLoggedIn" class="btn-wrap">
      <button class="logout-btn" @tap="handleLogout">
        退出登录
      </button>
    </view>

  </view>
</template>

<script>
import {
  getCurrentUser,
  login,
  updateUser,
  logout,
} from '@/modules/user/services/auth-service.js';

export default {
  name: 'UserProfile',
  data() {
    return {
      /** 当前登录用户对象，未登录时各字段为默认空值 */
      user: {
        nickname: '',
        avatar: '',
        openid: '',
        createdAt: '',
      },
      /** 是否已登录 */
      isLoggedIn: false,
      /** 编辑框：昵称 */
      editNickname: '',
      /** 编辑框：头像 URL */
      editAvatar: '',
      /** 保存中状态，防止重复提交 */
      isSaving: false,
    };
  },
  async onShow() {
    await this.loadUser();
  },
  methods: {
    /**
     * 从 auth-service 拉取当前用户，初始化页面数据
     */
    async loadUser() {
      try {
        const current = await getCurrentUser();
        if (current) {
          this.isLoggedIn = true;
          this.user = {
            nickname: current.nickname || '',
            avatar: current.avatar || '',
            openid: current.openid || '',
            createdAt: current.createdAt || '',
          };
          this.editNickname = this.user.nickname;
          this.editAvatar = this.user.avatar;
        } else {
          this.isLoggedIn = false;
          this.user = { nickname: '', avatar: '', openid: '', createdAt: '' };
          this.editNickname = '';
          this.editAvatar = '';
        }
      } catch (error) {
        uni.showToast({ title: '加载用户信息失败', icon: 'none' });
      }
    },
    /**
     * 保存：未登录调 login，已登录调 updateUser
     * 保存完毕后刷新页面展示数据，留在当前页
     */
    async handleSave() {
      if (this.isSaving) {
        return;
      }
      if (!this.editNickname.trim()) {
        uni.showToast({ title: '昵称不能为空', icon: 'none' });
        return;
      }
      this.isSaving = true;
      try {
        const current = await getCurrentUser();
        if (current === null) {
          await login({ nickname: this.editNickname, avatar: this.editAvatar });
        } else {
          await updateUser({ nickname: this.editNickname, avatar: this.editAvatar });
        }
        uni.showToast({ title: '保存成功', icon: 'success' });
        await this.loadUser();
      } catch (error) {
        uni.showToast({ title: error.message || '保存失败', icon: 'none' });
      } finally {
        this.isSaving = false;
      }
    },
    /**
     * 退出登录：二次确认后调 logout，清空页面数据
     */
    handleLogout() {
      uni.showModal({
        title: '退出登录',
        content: '确定要退出登录吗？',
        confirmText: '退出',
        cancelText: '取消',
        success: async (res) => {
          if (res.confirm) {
            try {
              await logout();
              this.isLoggedIn = false;
              this.user = { nickname: '', avatar: '', openid: '', createdAt: '' };
              this.editNickname = '';
              this.editAvatar = '';
              uni.showToast({ title: '已退出登录', icon: 'success' });
            } catch (error) {
              uni.showToast({ title: '退出失败，请重试', icon: 'none' });
            }
          }
        },
      });
    },
    /**
     * 将 ISO 8601 时间字符串格式化为 yyyy-MM-dd
     * @param {string} isoString
     * @returns {string}
     */
    formatDate(isoString) {
      if (!isoString) {
        return '';
      }
      const date = new Date(isoString);
      if (Number.isNaN(date.getTime())) {
        return isoString;
      }
      const pad = (n) => String(n).padStart(2, '0');
      return `${date.getFullYear()}-${pad(date.getMonth() + 1)}-${pad(date.getDate())}`;
    },
  },
};
</script>

<style scoped>
/*
 * 新中式 · 楚风册页 —— 楚菜文化数字博物馆
 * 色板：宣纸米 #F3EEE3 / 松烟墨 #2B2B28 / 印泥朱红 #B03A2E / 黛青 #5B7A6F
 * 楚汉金 #D4AF37：月洞窗描金、标题下短金线
 * 半透明色均由以上 token 推导，不新增色相
 */

.page {
  min-height: 100vh;
  background-color: #F3EEE3;
  /* 宣纸帘纹：双向极淡织纹，纯 CSS 无外链 */
  background-image:
    repeating-linear-gradient(45deg, rgba(43, 43, 40, 0.02) 0, rgba(43, 43, 40, 0.02) 2rpx, transparent 2rpx, transparent 14rpx),
    repeating-linear-gradient(-45deg, rgba(255, 255, 255, 0.06) 0, rgba(255, 255, 255, 0.06) 2rpx, transparent 2rpx, transparent 18rpx);
  padding: 0 40rpx 48rpx;
  box-sizing: border-box;
}

/* 墨线压顶：与宣纸页边齐平 */
.ink-bar {
  height: 4rpx;
  background-color: #2B2B28;
  margin: 0 -40rpx 36rpx;
}

/* 头像 + 只读信息区：册页白卡 */
.profile-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  background-color: #FFFFFF;
  border: 1rpx solid rgba(43, 43, 40, 0.12);
  border-radius: 8rpx;
  padding: 40rpx 32rpx;
  margin-bottom: 28rpx;
  box-shadow: 0 6rpx 20rpx rgba(43, 43, 40, 0.07);
}

/* 月洞窗：正圆 + 楚汉金描边 */
.avatar-wrap {
  width: 168rpx;
  height: 168rpx;
  border-radius: 50%;
  border: 2rpx solid #D4AF37;
  background-color: #FBF8EF;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 24rpx;
  box-sizing: border-box;
}

.avatar-img {
  display: block;
  width: 100%;
  height: 100%;
  border-radius: 50%;
}

/* 占位印章：朱红底、纸白字 */
.avatar-placeholder {
  width: 100%;
  height: 100%;
  background-color: #B03A2E;
  display: flex;
  align-items: center;
  justify-content: center;
}

.avatar-letter {
  font-family: "Songti SC", "Noto Serif CJK SC", "Source Han Serif SC", "SimSun", serif;
  font-size: 64rpx;
  font-weight: 700;
  color: #F7F3E8;
  line-height: 1;
}

/* 默认游客小人：宣纸米剪影置于朱红圆底之上 */
.avatar-figure {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: flex-end;
  width: 100%;
  height: 100%;
  padding-bottom: 30rpx;
  box-sizing: border-box;
}

/* 头部：正圆 */
.avatar-figure-head {
  width: 48rpx;
  height: 48rpx;
  border-radius: 50%;
  background-color: #F3EEE3;
}

/* 肩部：半圆，上两角圆角 */
.avatar-figure-shoulder {
  width: 92rpx;
  height: 46rpx;
  margin-top: 10rpx;
  border-radius: 92rpx 92rpx 0 0;
  background-color: #F3EEE3;
}

.header-nickname {
  font-family: "Songti SC", "Noto Serif CJK SC", "Source Han Serif SC", "SimSun", serif;
  font-size: 40rpx;
  font-weight: 700;
  color: #2B2B28;
  letter-spacing: 4rpx;
  line-height: 1.4;
  text-align: center;
}

/* 标题下短金线 */
.header-gold-line {
  width: 72rpx;
  height: 4rpx;
  background-color: #D4AF37;
  border-radius: 2rpx;
  margin-top: 16rpx;
  margin-bottom: 20rpx;
}

.header-meta {
  font-size: 24rpx;
  color: #5B7A6F;
  letter-spacing: 2rpx;
  line-height: 1.6;
  margin-top: 8rpx;
  text-align: center;
  word-break: break-all;
}

.hint-text {
  font-size: 24rpx;
  color: #5B7A6F;
  letter-spacing: 2rpx;
  line-height: 1.6;
  margin-top: 16rpx;
  text-align: center;
}

/* 编辑区：册页白卡 */
.section {
  background-color: #FFFFFF;
  border: 1rpx solid rgba(43, 43, 40, 0.12);
  border-radius: 8rpx;
  padding: 40rpx 32rpx;
  margin-bottom: 28rpx;
  box-shadow: 0 6rpx 20rpx rgba(43, 43, 40, 0.07);
}

.field-block {
  margin-bottom: 28rpx;
}

.field-block:last-child {
  margin-bottom: 0;
}

.field-label {
  display: block;
  font-family: "Songti SC", "Noto Serif CJK SC", "Source Han Serif SC", "SimSun", serif;
  font-size: 28rpx;
  font-weight: 600;
  color: rgba(43, 43, 40, 0.6);
  letter-spacing: 4rpx;
  margin-bottom: 16rpx;
}

/* 按钮区 */
.btn-wrap {
  margin-bottom: 28rpx;
}

.save-btn,
.logout-btn {
  width: 100%;
  height: 88rpx;
  line-height: 88rpx;
  padding: 0;
  border-radius: 8rpx;
  font-family: "Songti SC", "Noto Serif CJK SC", "Source Han Serif SC", "SimSun", serif;
  font-size: 30rpx;
  font-weight: 600;
  letter-spacing: 8rpx;
  box-sizing: border-box;
}

/* 去掉 uni-app 按钮默认边框线 */
.save-btn::after,
.logout-btn::after {
  border: none;
}

/* 保存：印泥朱红底、白字 */
.save-btn {
  background-color: #B03A2E;
  color: #FFFFFF;
  border: 1rpx solid #B03A2E;
  box-shadow: 0 6rpx 20rpx rgba(176, 58, 46, 0.18);
}

/* 退出登录：宣纸底、松烟墨字、细线描边 */
.logout-btn {
  background-color: transparent;
  color: #2B2B28;
  border: 1rpx solid rgba(43, 43, 40, 0.45);
}
</style>
