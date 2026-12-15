<template>
  <view class="page">
    <!-- 加载状态 -->
    <loading-state v-if="isLoading" />

    <!-- 错误状态 -->
    <error-message v-else-if="errorMsg" :message="errorMsg" />

    <!-- 空状态：极细圆圈 + 淡墨图标 -->
    <view v-else-if="list.length === 0" class="empty-state">
      <view class="empty-ring">
        <uni-icons type="location" size="60" color="rgba(43,43,40,0.35)" />
      </view>
      <text class="empty-text">附近暂无餐厅</text>
    </view>

    <!-- 核心列表：楚风册页卡片 -->
    <view v-else class="list-wrap">
      <view
        v-for="item in list"
        :key="item.id"
        class="card"
      >
        <!-- 卡片头部：餐厅名称 + 距离 -->
        <view class="card-header">
          <text class="card-name">{{ item.name }}</text>
          <text class="card-distance">{{ item.distanceText }}</text>
        </view>

        <!-- 营业时间 -->
        <view class="card-row">
          <text class="card-label">营业时间</text>
          <text class="card-value">{{ item.businessHours.open }} - {{ item.businessHours.close }}</text>
        </view>

        <!-- 招牌菜品（前 2 道） -->
        <view class="card-row">
          <text class="card-label">招牌菜品</text>
          <text class="card-value">{{ getTopDishes(item.signatureDishes) }}</text>
        </view>
      </view>
    </view>
  </view>
</template>

<script>
import { lbsApi } from '@/platform/api.js';
import { sortRestaurantsByDistance } from '@/modules/lbs/domain/distance.js';
import LoadingState from '@/shared/components/loading-state.vue';
import ErrorMessage from '@/shared/components/error-message.vue';

export default {
  name: 'NearbyPage',
  components: {
    LoadingState,
    ErrorMessage,
  },
  data() {
    return {
      /** 是否正在加载 */
      isLoading: true,
      /** 错误信息，无错误时为空字符串 */
      errorMsg: '',
      /** 按距离排序后的餐厅列表 */
      list: [],
    };
  },
  async onShow() {
    await this.loadData();
  },
  methods: {
    /**
     * 并行获取用户位置和全量餐厅列表，计算距离后排序渲染
     */
    async loadData() {
      this.isLoading = true;
      this.errorMsg = '';
      this.list = [];

      try {
        const [location, restaurantResult] = await Promise.all([
          lbsApi.getCurrentLocation(),
          Promise.resolve(lbsApi.getRestaurantsByTimeSlot()),
        ]);

        const { list: restaurants } = restaurantResult;

        this.list = sortRestaurantsByDistance(
          restaurants,
          location.latitude,
          location.longitude,
        );
      } catch (error) {
        this.errorMsg = error.message || '获取附近餐厅失败，请稍后重试';
      } finally {
        this.isLoading = false;
      }
    },

    /**
     * 取招牌菜品前 2 道，拼接为逗号分隔的字符串
     * @param {string[]} dishes - 招牌菜品数组
     * @returns {string} 格式化后的菜品字符串
     */
    getTopDishes(dishes) {
      if (!Array.isArray(dishes) || dishes.length === 0) {
        return '暂无';
      }
      return dishes.slice(0, 2).join('、');
    },
  },
};
</script>

<style scoped>
/*
 * 新中式 · 楚风册页 —— 楚菜文化数字博物馆
 * 色板（style-presets #21）：宣纸米 #F3EEE3 / 松烟墨 #2B2B28 / 印泥朱红 #B03A2E / 黛青 #5B7A6F
 * 半透明色均由以上 token 推导，不新增色相
 */

.page {
  min-height: 100vh;
  background-color: #F3EEE3;
  /* 宣纸帘纹：双向极淡织纹，纯 CSS 无外链 */
  background-image:
    repeating-linear-gradient(45deg, rgba(43, 43, 40, 0.02) 0, rgba(43, 43, 40, 0.02) 2rpx, transparent 2rpx, transparent 14rpx),
    repeating-linear-gradient(-45deg, rgba(255, 255, 255, 0.06) 0, rgba(255, 255, 255, 0.06) 2rpx, transparent 2rpx, transparent 18rpx);
}

/* 墨线压顶 */
.page::before {
  content: '';
  display: block;
  height: 4rpx;
  background-color: #2B2B28;
}

/* 列表容器：左右 48rpx 大留白 */
.list-wrap {
  display: flex;
  flex-direction: column;
  padding: 32rpx 48rpx 40rpx;
}

/* 册页卡片：白页贴于宣纸之上 */
.card {
  display: flex;
  flex-direction: column;
  background-color: #FFFFFF;
  border: 1rpx solid rgba(43, 43, 40, 0.12);
  border-radius: 8rpx;
  padding: 40rpx 32rpx;
  margin-bottom: 28rpx;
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

/* 信息行：左标签、右深墨内容 */
.card-row {
  display: flex;
  align-items: flex-start;
  margin-top: 18rpx;
}

.card-label {
  width: 140rpx;
  flex-shrink: 0;
  font-size: 26rpx;
  color: rgba(43, 43, 40, 0.5);
  letter-spacing: 2rpx;
  line-height: 1.7;
}

.card-value {
  flex: 1;
  min-width: 0;
  font-size: 26rpx;
  color: #2B2B28;
  line-height: 1.7;
}

/* 空状态：极细圆圈 + 淡墨图标 + 大面积留白 */
.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding-top: 160rpx;
}

.empty-ring {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 200rpx;
  height: 200rpx;
  border-radius: 50%;
  border: 1rpx solid rgba(43, 43, 40, 0.22);
}

.empty-text {
  margin-top: 36rpx;
  font-size: 26rpx;
  color: rgba(43, 43, 40, 0.5);
  letter-spacing: 8rpx;
}
</style>
