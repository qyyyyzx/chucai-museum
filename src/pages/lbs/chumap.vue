<template>
  <view class="page">
    <!-- 顶部时间轴 -->
    <time-slot-bar
      :modelValue="selectedSlot"
      @change="onSlotChange"
      @detail="openSlotDetail"
    />

    <!-- 主体内容区 -->
    <view class="body">
      <!-- 加载状态 -->
      <loading-state v-if="isLoading" />

      <!-- 错误状态 -->
      <error-message v-else-if="errorMsg" :message="errorMsg" />

      <!-- 空状态 -->
      <view v-else-if="restaurants.length === 0" class="empty-state">
        <uni-icons type="shop" size="60" color="#cccccc" />
        <text class="empty-text">该时辰暂无推荐餐厅</text>
      </view>

      <!-- 餐厅列表 -->
      <view v-else class="list-wrap">
        <view
          v-for="item in restaurants"
          :key="item.id"
          class="card"
          @click="openDetail(item)"
        >
          <!-- 卡片头部：餐厅名称 + 距离 -->
          <view class="card-header">
            <text class="card-name">{{ item.name }}</text>
            <text class="card-distance">{{ item.distanceText }}</text>
          </view>

          <!-- 营业时间 -->
          <view class="card-row">
            <text class="card-label">营业时间</text>
            <text class="card-value">
              {{ item.businessHours.open }} - {{ item.businessHours.close }}
              <text v-if="item.businessHours.remark" class="card-remark">
                （{{ item.businessHours.remark }}）
              </text>
            </text>
          </view>

          <!-- 招牌菜品（前 2 道） -->
          <view class="card-row">
            <text class="card-label">招牌菜品</text>
            <text class="card-value">{{ getTopDishes(item.signatureDishes) }}</text>
          </view>
        </view>
      </view>
    </view>

    <!-- 餐厅详情弹窗（从底部滑出） -->
    <uni-popup
      ref="popup"
      type="bottom"
      :safe-area="false"
      @maskClick="closeDetail"
    >
      <view class="popup-card">
        <!-- 弹窗顶部：餐厅名称 + 关闭按钮 -->
        <view class="popup-header">
          <text class="popup-name">
            {{ selectedRestaurant ? selectedRestaurant.name : '' }}
          </text>
          <uni-icons
            type="close"
            size="24"
            color="#666666"
            class="popup-close"
            @click="closeDetail"
          />
        </view>

        <!-- 弹窗内容，仅在数据就绪时渲染 -->
        <view v-if="popupVisible && selectedRestaurant">
          <!-- 地址行 -->
          <view class="popup-row">
            <text class="popup-label">地址</text>
            <text class="popup-value">{{ selectedRestaurant.address }}</text>
          </view>

          <!-- 营业时间行 -->
          <view class="popup-row">
            <text class="popup-label">营业时间</text>
            <text class="popup-value">
              {{ selectedRestaurant.businessHours.open }} - {{ selectedRestaurant.businessHours.close }}
              <text v-if="selectedRestaurant.businessHours.remark" class="popup-remark">
                （{{ selectedRestaurant.businessHours.remark }}）
              </text>
            </text>
          </view>

          <!-- 招牌菜品区（全部展示） -->
          <view class="popup-row popup-row--wrap">
            <text class="popup-label">招牌菜品</text>
            <view class="popup-tags">
              <uni-tag
                v-for="(dish, index) in selectedRestaurant.signatureDishes"
                :key="index"
                :text="dish"
                type="default"
                size="normal"
              />
            </view>
          </view>
        </view>

        <!-- 底部一键导航按钮 -->
        <view class="popup-footer">
          <view class="navigate-btn" @click="handleNavigate">
            <text class="navigate-btn-text">一键导航</text>
          </view>
        </view>
      </view>
    </uni-popup>
    <!-- 时辰文化介绍弹窗 -->
    <time-slot-detail
      ref="slotDetail"
      :slotInfo="currentSlotInfo"
    />
  </view>
</template>

<script>
import { lbsApi } from '@/platform/api.js';
import { getCurrentTimeSlot, getTimeSlotInfo } from '@/modules/lbs/domain/time-slots.js';
import { sortRestaurantsByDistance } from '@/modules/lbs/domain/distance.js';
import TimeSlotBar from '@/pages/lbs/components/TimeSlotBar.vue';
import TimeSlotDetail from '@/pages/lbs/components/TimeSlotDetail.vue';
import LoadingState from '@/shared/components/loading-state.vue';
import ErrorMessage from '@/shared/components/error-message.vue';

/**
 * 楚菜地图主页面 - 筷乐寻楚
 *
 * 页面结构：
 * - 顶部：TimeSlotBar 时间轴（时辰切换）
 * - 主体：餐厅列表（按距离排序，含加载/错误/空状态）
 * - 底部：餐厅详情弹窗（uni-popup，含一键导航）
 */
export default {
  name: 'ChumapPage',

  components: {
    TimeSlotBar,
    LoadingState,
    ErrorMessage,
    TimeSlotDetail,
  },

  data() {
    return {
      /** 当前选中的时辰 slot 标识 */
      selectedSlot: getCurrentTimeSlot(),

      /** 是否正在加载（初始 true 避免闪空状态） */
      isLoading: true,

      /** 错误信息，无错误时为空字符串 */
      errorMsg: '',

      /** 当前时辰的餐厅列表，每项已附带 distanceKm 和 distanceText */
      restaurants: [],

      /** 缓存的用户位置坐标，避免切换时辰时重复定位 */
      userLocation: null,

      /** 弹窗中当前展示的餐厅对象 */
      selectedRestaurant: null,

      /** 弹窗内容是否可渲染（与动画解耦，避免关闭时属性访问报错） */
      popupVisible: false,
      /** 当前"时辰详情"弹窗显示的时辰对象 */
      currentSlotInfo: null,
    };
  },

  async onShow() {
    this.selectedSlot = getCurrentTimeSlot();
    await this.loadRestaurants(this.selectedSlot);
  },

  methods: {
    /**
     * 加载指定时辰的餐厅列表
     * @param {string} slot - 时辰 slot 标识
     */
    async loadRestaurants(slot) {
      this.isLoading = true;
      this.errorMsg = '';

      try {
        if (!this.userLocation) {
          this.userLocation = await lbsApi.getCurrentLocation();
        }

        const { list } = lbsApi.getRestaurantsByTimeSlot(slot);

        this.restaurants = sortRestaurantsByDistance(
          list,
          this.userLocation.latitude,
          this.userLocation.longitude,
        );
      } catch (error) {
        this.errorMsg = error.message || '获取餐厅列表失败，请稍后重试';
      } finally {
        this.isLoading = false;
      }
    },

    /**
     * 时间轴切换时辰
     * @param {string} slot - 新选中的时辰 slot
     */
    async onSlotChange(slot) {
      this.selectedSlot = slot;
      await this.loadRestaurants(slot);
    },

    /**
     * 取招牌菜品前 2 道拼接为字符串
     * @param {string[]} dishes
     * @returns {string}
     */
    getTopDishes(dishes) {
      if (!Array.isArray(dishes) || dishes.length === 0) {
        return '暂无';
      }
      return dishes.slice(0, 2).join('、');
    },

    /**
     * 打开餐厅详情弹窗
     * @param {Object} item - 餐厅对象
     */
    openDetail(item) {
      this.selectedRestaurant = item;
      this.popupVisible = true;
      this.$refs.popup.open();
    },

    /**
     * 关闭弹窗
     */
    closeDetail() {
      this.$refs.popup.close();
      this.popupVisible = false;
      setTimeout(() => {
        this.selectedRestaurant = null;
      }, 300);
    },

    /**
     * 一键导航：调用系统地图
     */
    handleNavigate() {
      if (!this.selectedRestaurant) {
        return;
      }
      const { coordinates, name, address } = this.selectedRestaurant;
      uni.openLocation({
        latitude: coordinates.latitude,
        longitude: coordinates.longitude,
        name,
        address,
        scale: 18,
      });
    },
    /**
     * 打开时辰文化介绍弹窗
     * @param {string} slot - 时辰 slot 标识（如 'wu'）
     */
    openSlotDetail(slot) {
      const info = getTimeSlotInfo(slot);
      if (!info) {
        return;
      }
      this.currentSlotInfo = info;
      this.$nextTick(() => {
        this.$refs.slotDetail.open();
      });
    },
  },
};
</script>

<style scoped>
/*
 * 新中式 · 楚风册页 —— 楚菜文化数字博物馆
 * 色板（style-presets #21）：宣纸米 #F3EEE3 / 松烟墨 #2B2B28 / 印泥朱红 #B03A2E / 黛青 #5B7A6F
 * 楚汉金 #D4AF37：弹窗细金边、界格装饰
 * 半透明色均由以上 token 推导，不新增色相
 */

/* 整体页面：宣纸米底 + 宣纸帘纹，全屏高度，纵向布局 */
.page {
  background-color: #F3EEE3;
  /* 宣纸帘纹：双向极淡织纹，纯 CSS 无外链 */
  background-image:
    repeating-linear-gradient(45deg, rgba(43, 43, 40, 0.02) 0, rgba(43, 43, 40, 0.02) 2rpx, transparent 2rpx, transparent 14rpx),
    repeating-linear-gradient(-45deg, rgba(255, 255, 255, 0.06) 0, rgba(255, 255, 255, 0.06) 2rpx, transparent 2rpx, transparent 18rpx);
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

/* 墨线压顶 */
.page::before {
  content: '';
  display: block;
  flex-shrink: 0;
  height: 4rpx;
  background-color: #2B2B28;
}

/* 主体内容区：撑满剩余空间，四周留白对齐册页规范 */
.body {
  flex: 1;
  padding: 32rpx 48rpx 40rpx;
  box-sizing: border-box;
}

/* 空状态：极细圆圈 + 淡墨图标 + 大面积留白（圆圈由伪元素绘制，不改 DOM 结构） */
.empty-state {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding-top: 160rpx;
}

/* 极细圆圈：绝对定位套在 60px 图标外圈 */
.empty-state::before {
  content: '';
  position: absolute;
  top: 120rpx;
  left: 50%;
  transform: translateX(-50%);
  width: 200rpx;
  height: 200rpx;
  box-sizing: border-box;
  border-radius: 50%;
  border: 1rpx solid rgba(43, 43, 40, 0.22);
}

.empty-text {
  /* 圆圈底部约 320rpx，文字下压至圆圈之外 */
  margin-top: 56rpx;
  font-size: 26rpx;
  color: rgba(43, 43, 40, 0.5);
  letter-spacing: 8rpx;
}

/* 餐厅列表 */
.list-wrap {
  display: flex;
  flex-direction: column;
  gap: 28rpx;
}

/* 餐厅卡片：楚风册页，白页贴于宣纸之上 */
.card {
  background-color: #FFFFFF;
  border: 1rpx solid rgba(43, 43, 40, 0.12);
  border-radius: 8rpx;
  padding: 40rpx 32rpx;
  box-shadow: 0 6rpx 20rpx rgba(43, 43, 40, 0.07);
}

/* 卡片头部：餐厅名称 + 距离，下接界格细线 */
.card-header {
  position: relative;
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  padding-bottom: 20rpx;
  margin-bottom: 8rpx;
  border-bottom: 1rpx solid rgba(43, 43, 40, 0.12);
}

/* 界格左端压一截朱红短笔，取印章意 */
.card-header::after {
  content: '';
  position: absolute;
  left: 0;
  bottom: -1rpx;
  width: 40rpx;
  height: 4rpx;
  background-color: #B03A2E;
}

.card-name {
  flex: 1;
  min-width: 0;
  font-family: "Songti SC", "Noto Serif CJK SC", "Source Han Serif SC", "SimSun", serif;
  font-size: 34rpx;
  font-weight: 700;
  color: #2B2B28;
  letter-spacing: 2rpx;
  line-height: 1.4;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

/* 距离：黛青小字 */
.card-distance {
  flex-shrink: 0;
  margin-left: 16rpx;
  font-size: 26rpx;
  color: #5B7A6F;
  letter-spacing: 2rpx;
  line-height: 1.4;
  white-space: nowrap;
}

.card-row {
  display: flex;
  align-items: flex-start;
  margin-top: 18rpx;
}

.card-label {
  font-size: 26rpx;
  color: rgba(43, 43, 40, 0.5);
  width: 140rpx;
  flex-shrink: 0;
  letter-spacing: 2rpx;
  line-height: 1.7;
}

.card-value {
  font-size: 26rpx;
  color: #2B2B28;
  flex: 1;
  line-height: 1.7;
}

.card-remark {
  font-size: 24rpx;
  color: rgba(43, 43, 40, 0.38);
}

/* ========== 弹窗样式 ========== */
/* 弹窗主体：白底细金边，圆角收至 8rpx */
.popup-card {
  background-color: #FFFFFF;
  border-top: 2rpx solid #D4AF37;
  border-radius: 8rpx 8rpx 0 0;
  padding: 32rpx;
  max-height: 70vh;
  overflow-y: auto;
  box-sizing: border-box;
  box-shadow: 0 -6rpx 20rpx rgba(43, 43, 40, 0.07);
}

.popup-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: 24rpx;
  border-bottom: 1rpx solid rgba(43, 43, 40, 0.12);
}

.popup-name {
  flex: 1;
  min-width: 0;
  padding-right: 16rpx;
  font-family: "Songti SC", "Noto Serif CJK SC", "Source Han Serif SC", "SimSun", serif;
  font-size: 36rpx;
  font-weight: 700;
  color: #2B2B28;
  letter-spacing: 2rpx;
  line-height: 1.4;
}

.popup-close {
  cursor: pointer;
  flex-shrink: 0;
}

.popup-row {
  display: flex;
  align-items: flex-start;
  margin-top: 24rpx;
}

.popup-row--wrap {
  align-items: flex-start;
}

.popup-label {
  font-size: 28rpx;
  color: rgba(43, 43, 40, 0.5);
  width: 160rpx;
  flex-shrink: 0;
  letter-spacing: 2rpx;
}

.popup-value {
  font-size: 28rpx;
  color: #2B2B28;
  flex: 1;
  line-height: 1.7;
}

.popup-remark {
  font-size: 24rpx;
  color: rgba(43, 43, 40, 0.38);
}

.popup-tags {
  flex: 1;
  display: flex;
  flex-wrap: wrap;
  gap: 16rpx;
}

.popup-footer {
  margin-top: 40rpx;
}

/* 一键导航：印泥朱红主按钮 */
.navigate-btn {
  width: 100%;
  height: 88rpx;
  background-color: #B03A2E;
  border-radius: 8rpx;
  display: flex;
  align-items: center;
  justify-content: center;
}

.navigate-btn-text {
  font-family: "Songti SC", "Noto Serif CJK SC", "Source Han Serif SC", "SimSun", serif;
  font-size: 30rpx;
  color: #F7F3E8;
  font-weight: 700;
  letter-spacing: 4rpx;
}
</style>
