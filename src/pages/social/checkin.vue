<template>
  <view class="page">
    <!-- 新建打卡区域 -->
    <view class="section">
      <view class="section-title">
        <text>记录此刻</text>
      </view>

      <!-- 照片选择 -->
      <view class="photo-block">
        <view class="photo-grid">
          <view v-for="(image, index) in selectedImages" :key="index" class="photo-item">
            <image :src="image" class="photo-img" mode="aspectFill" @tap="previewImage(index)" />
            <view class="photo-remove" @tap="removeImage(index)">
              <uni-icons type="clear" size="22" color="#B03A2E" />
            </view>
          </view>
          <view v-if="selectedImages.length < 3" class="photo-add" @tap="chooseImage">
            <uni-icons type="plusempty" size="36" color="rgba(43,43,40,0.35)" />
            <text class="photo-add-text">添加照片</text>
          </view>
        </view>
        <text class="photo-tip">最多选择 3 张照片，保存后以 base64 格式存储</text>
      </view>

      <!-- 打卡感想 -->
      <view class="field-block">
        <text class="field-label">打卡感想</text>
        <uni-easyinput
          v-model="note"
          type="textarea"
          :maxlength="200"
          placeholder="写下你此刻的楚菜体验，例如：第一次见到活水养武昌鱼，太开眼了"
          primary-color="#B03A2E"
          placeholder-style="color: rgba(43, 43, 40, 0.35)"
          :styles="{ color: '#2B2B28', backgroundColor: '#FBF8EF', disableColor: '#EAE3D2', borderColor: 'rgba(43, 43, 40, 0.22)' }"
        />
      </view>

      <!-- 打卡地点 -->
      <view class="field-block">
        <text class="field-label">打卡地点</text>
        <uni-easyinput
          v-model="location"
          placeholder="例如：楚菜文化数字博物馆 展陈大厅"
          primary-color="#B03A2E"
          placeholder-style="color: rgba(43, 43, 40, 0.35)"
          :styles="{ color: '#2B2B28', backgroundColor: '#FBF8EF', disableColor: '#EAE3D2', borderColor: 'rgba(43, 43, 40, 0.22)' }"
        />
      </view>

      <button class="save-btn" :loading="isSaving" @tap="handleSave">
        保存打卡
      </button>
    </view>

    <!-- 历史打卡记录 -->
    <view class="section">
      <view class="section-title">
        <text>我的打卡记录</text>
        <text class="section-count">共 {{ records.length }} 条</text>
      </view>

      <loading-state :visible="isLoading" text="加载打卡记录中..." />

      <view v-if="!isLoading && records.length > 0" class="record-list">
        <uni-card
          v-for="record in records"
          :key="record.id"
          class="record-card"
          margin="0 0 28rpx 0"
          spacing="0"
          padding="40rpx 32rpx"
          shadow="0 6rpx 20rpx rgba(43, 43, 40, 0.07)"
        >
          <view class="record-head">
            <view class="record-meta">
              <text class="record-time">{{ formatTime(record.createdAt) }}</text>
              <text v-if="record.location" class="record-location">{{ record.location }}</text>
            </view>
            <view class="record-actions">
              <uni-tag
                text="楚菜打卡"
                type="error"
                size="small"
                :inverted="true"
                custom-style="color: #B03A2E; border-color: rgba(176, 58, 46, 0.55); background-color: #FBF8EF; border-radius: 2rpx; padding: 6rpx 14rpx; font-family: 'Songti SC', 'Noto Serif CJK SC', 'Source Han Serif SC', 'SimSun', serif; letter-spacing: 4rpx;"
              />
              <view class="record-share" @tap="handleShare(record)">
                <uni-icons type="redo" size="20" color="#B03A2E" />
              </view>
              <view class="record-delete" @tap="handleDelete(record)">
                <uni-icons type="trash" size="20" color="rgba(43,43,40,0.45)" />
              </view>
            </view>
          </view>
          <text v-if="record.note" class="record-note">{{ record.note }}</text>
          <view v-if="record.images.length > 0" class="record-images">
            <image
              v-for="(image, index) in record.images"
              :key="index"
              :src="image"
              class="record-img"
              mode="aspectFill"
              @tap="previewRecordImage(record, index)"
            />
          </view>
        </uni-card>
      </view>

      <view v-else-if="!isLoading" class="empty-state">
        <view class="empty-ring">
          <uni-icons type="camera-filled" size="60" color="rgba(43,43,40,0.35)" />
        </view>
        <text class="empty-text">还没有打卡记录，拍下你的第一张楚菜瞬间吧</text>
      </view>
    </view>
  </view>
</template>

<script>
import { createCheckin, getCheckinRecords, deleteCheckinRecord } from '@/modules/social/services/checkin-service.js';
import { buildShareText } from '@/modules/social/domain/checkin-record.js';
import LoadingState from '@/shared/components/loading-state.vue';
import ErrorMessage from '@/shared/components/error-message.vue';

export default {
  name: 'SocialCheckin',
  components: {
    LoadingState,
    ErrorMessage,
  },
  data() {
    return {
      selectedImages: [],
      note: '',
      location: '',
      isSaving: false,
      isLoading: false,
      records: [],
    };
  },
  onShow() {
    this.loadRecords();
  },
  /**
   * 微信小程序原生分享：用户点右上角菜单「转发」时触发
   */
  onShareAppMessage() {
    return {
      title: '来楚菜文化数字博物馆，一起打卡楚菜吧',
      path: '/pages/social/checkin',
    };
  },
  methods: {
    /**
     * 选择打卡照片（H5 模式返回 blob URL，保存前会统一转 base64）
     */
    chooseImage() {
      const remain = 3 - this.selectedImages.length;
      uni.chooseImage({
        count: remain,
        sizeType: ['compressed'],
        success: (res) => {
          this.selectedImages = this.selectedImages.concat(res.tempFilePaths || []);
        },
      });
    },
    /**
     * 从待保存列表移除一张照片
     */
    removeImage(index) {
      this.selectedImages.splice(index, 1);
    },
    /**
     * 预览待保存的照片
     */
    previewImage(index) {
      uni.previewImage({
        current: index,
        urls: this.selectedImages,
      });
    },
    /**
     * 预览历史记录里的照片
     */
    previewRecordImage(record, index) {
      uni.previewImage({
        current: index,
        urls: record.images,
      });
    },
    /**
     * 保存打卡记录：blob URL 转 base64 后写入 localStorage
     */
    async handleSave() {
      if (this.isSaving) {
        return;
      }
      if (!this.note.trim() && this.selectedImages.length === 0) {
        uni.showToast({ title: '请填写感想或选择照片', icon: 'none' });
        return;
      }

      this.isSaving = true;
      try {
        await createCheckin({
          note: this.note,
          images: this.selectedImages,
          location: this.location,
        });
        uni.showToast({ title: '打卡成功', icon: 'success' });
        this.note = '';
        this.location = '';
        this.selectedImages = [];
        this.loadRecords();
      } catch (error) {
        uni.showToast({ title: error.message || '保存失败', icon: 'none' });
      } finally {
        this.isSaving = false;
      }
    },
    /**
     * 加载历史打卡记录
     */
    loadRecords() {
      this.isLoading = true;
      try {
        this.records = getCheckinRecords();
      } catch (error) {
        uni.showToast({ title: '记录加载失败', icon: 'none' });
        this.records = [];
      } finally {
        this.isLoading = false;
      }
    },
    /**
     * 分享一条打卡记录：生成分享文案并复制到剪贴板
     * H5 端可粘贴到任意社交平台；微信端还可用右上角菜单原生转发
     */
    handleShare(record) {
      const text = buildShareText(record);
      uni.setClipboardData({
        data: text,
        success: () => {
          uni.showToast({ title: '分享文案已复制，去粘贴吧', icon: 'none' });
        },
        fail: () => {
          uni.showToast({ title: '复制失败，请重试', icon: 'none' });
        },
      });
    },
    /**
     * 确认后删除一条打卡记录
     */
    handleDelete(record) {
      uni.showModal({
        title: '删除打卡',
        content: '确定删除这条打卡记录吗？删除后不可恢复。',
        confirmText: '删除',
        cancelText: '取消',
        success: (res) => {
          if (res.confirm) {
            const removed = deleteCheckinRecord(record.id);
            if (removed) {
              uni.showToast({ title: '已删除', icon: 'success' });
            } else {
              uni.showToast({ title: '记录不存在', icon: 'none' });
            }
            this.loadRecords();
          }
        },
      });
    },
    /**
     * 格式化时间显示
     */
    formatTime(isoString) {
      if (!isoString) {
        return '';
      }
      const date = new Date(isoString);
      if (Number.isNaN(date.getTime())) {
        return isoString;
      }
      const pad = (n) => String(n).padStart(2, '0');
      return `${date.getFullYear()}-${pad(date.getMonth() + 1)}-${pad(date.getDate())} ${pad(date.getHours())}:${pad(date.getMinutes())}`;
    },
  },
};
</script>

<style scoped>
/*
 * 新中式 · 楚风册页 —— 楚菜文化数字博物馆
 * 色板：宣纸米 #F3EEE3 / 松烟墨 #2B2B28 / 印泥朱红 #B03A2E / 黛青 #5B7A6F
 * 半透明色均由以上 token 推导，不新增色相
 */

.page {
  min-height: 100vh;
  background-color: #F3EEE3;
  /* 宣纸帘纹：双向极淡织纹，纯 CSS 无外链 */
  background-image:
    repeating-linear-gradient(45deg, rgba(43, 43, 40, 0.02) 0, rgba(43, 43, 40, 0.02) 2rpx, transparent 2rpx, transparent 14rpx),
    repeating-linear-gradient(-45deg, rgba(255, 255, 255, 0.06) 0, rgba(255, 255, 255, 0.06) 2rpx, transparent 2rpx, transparent 18rpx);
  padding-bottom: 40rpx;
  box-sizing: border-box;
}

/* 墨线压顶 */
.page::before {
  content: '';
  display: block;
  height: 4rpx;
  background-color: #2B2B28;
}

/* 册页白卡：白页贴于宣纸之上 */
.section {
  background-color: #FFFFFF;
  border: 1rpx solid rgba(43, 43, 40, 0.12);
  border-radius: 8rpx;
  padding: 40rpx 32rpx;
  margin: 28rpx 48rpx 0;
  box-shadow: 0 6rpx 20rpx rgba(43, 43, 40, 0.07);
}

/* 题签：衬线松烟墨，下接界格细线 + 朱红短笔 */
.section-title {
  position: relative;
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  padding-bottom: 18rpx;
  margin-bottom: 24rpx;
  border-bottom: 1rpx solid rgba(43, 43, 40, 0.12);
  font-family: "Songti SC", "Noto Serif CJK SC", "Source Han Serif SC", "SimSun", serif;
  font-size: 34rpx;
  font-weight: 700;
  color: #2B2B28;
  letter-spacing: 2rpx;
}

.section-title::after {
  content: '';
  position: absolute;
  left: 0;
  bottom: -1rpx;
  width: 40rpx;
  height: 4rpx;
  background-color: #B03A2E;
}

.section-count {
  font-size: 24rpx;
  font-weight: 400;
  color: rgba(43, 43, 40, 0.5);
  letter-spacing: 2rpx;
}

.photo-grid {
  display: flex;
  flex-wrap: wrap;
}

.photo-item {
  position: relative;
  width: 200rpx;
  height: 200rpx;
  margin: 0 16rpx 16rpx 0;
}

/* 照片：极细墨线压边，不做花哨圆角 */
.photo-img {
  display: block;
  width: 100%;
  height: 100%;
  border: 1rpx solid rgba(43, 43, 40, 0.15);
  border-radius: 2rpx;
  box-sizing: border-box;
  background-color: #EAE3D2;
}

.photo-remove {
  position: absolute;
  top: -14rpx;
  right: -14rpx;
  width: 48rpx;
  height: 48rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: #FBF8EF;
  border: 1rpx solid rgba(43, 43, 40, 0.12);
  border-radius: 50%;
}

.photo-add {
  width: 200rpx;
  height: 200rpx;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background-color: #FBF8EF;
  border: 1rpx dashed rgba(43, 43, 40, 0.25);
  border-radius: 2rpx;
  box-sizing: border-box;
}

.photo-add-text {
  margin-top: 8rpx;
  font-size: 22rpx;
  color: rgba(43, 43, 40, 0.45);
  letter-spacing: 2rpx;
}

.photo-tip {
  display: block;
  margin-top: 12rpx;
  font-size: 22rpx;
  color: rgba(43, 43, 40, 0.45);
  letter-spacing: 2rpx;
  line-height: 1.6;
}

.field-block {
  margin-top: 28rpx;
}

/* 字段题签：衬线松烟墨 */
.field-label {
  display: block;
  margin-bottom: 14rpx;
  font-family: "Songti SC", "Noto Serif CJK SC", "Source Han Serif SC", "SimSun", serif;
  font-size: 26rpx;
  font-weight: 600;
  color: #2B2B28;
  letter-spacing: 4rpx;
  line-height: 1.5;
}

/* 朱红印章按钮：白文、内嵌细刻线 */
.save-btn {
  margin-top: 40rpx;
  height: 88rpx;
  line-height: 88rpx;
  padding: 0;
  background-color: #B03A2E;
  color: #F7F3E8;
  border: none;
  border-radius: 2rpx;
  box-shadow: inset 0 0 0 2rpx rgba(247, 243, 232, 0.32);
  font-family: "Songti SC", "Noto Serif CJK SC", "Source Han Serif SC", "SimSun", serif;
  font-size: 30rpx;
  font-weight: 600;
  letter-spacing: 8rpx;
}

.save-btn::after {
  border: none;
}

.record-list {
  display: flex;
  flex-direction: column;
}

/* 历史记录册页白卡：底色 / 墨线 / 圆角 8rpx 由 uni-card 视觉属性给出，此处补墨线色 */
.record-card {
  border-color: rgba(43, 43, 40, 0.12);
  border-radius: 8rpx;
}

.record-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding-bottom: 16rpx;
  margin-bottom: 16rpx;
  border-bottom: 1rpx solid rgba(43, 43, 40, 0.12);
}

.record-meta {
  display: flex;
  flex-direction: column;
}

.record-time {
  font-size: 24rpx;
  color: rgba(43, 43, 40, 0.5);
  letter-spacing: 2rpx;
}

.record-location {
  margin-top: 6rpx;
  font-size: 24rpx;
  color: #5B7A6F;
  letter-spacing: 2rpx;
}

.record-actions {
  display: flex;
  align-items: center;
}

.record-share {
  margin-left: 16rpx;
  padding: 8rpx;
}

.record-delete {
  margin-left: 16rpx;
  padding: 8rpx;
}

.record-note {
  display: block;
  font-size: 28rpx;
  color: #2B2B28;
  line-height: 1.7;
}

.record-images {
  display: flex;
  flex-wrap: wrap;
  margin-top: 20rpx;
}

/* 记录照片：极细墨线压边，不做花哨圆角 */
.record-img {
  display: block;
  width: 200rpx;
  height: 200rpx;
  border: 1rpx solid rgba(43, 43, 40, 0.15);
  border-radius: 2rpx;
  box-sizing: border-box;
  background-color: #EAE3D2;
  margin: 0 16rpx 16rpx 0;
}

/* 空状态：极细圆圈 + 淡墨图标 + 大面积留白 */
.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 24rpx 0 16rpx;
}

.empty-ring {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 180rpx;
  height: 180rpx;
  border-radius: 50%;
  border: 1rpx solid rgba(43, 43, 40, 0.22);
}

.empty-text {
  margin-top: 28rpx;
  font-size: 26rpx;
  color: rgba(43, 43, 40, 0.5);
  letter-spacing: 4rpx;
  line-height: 1.6;
  text-align: center;
}
</style>
