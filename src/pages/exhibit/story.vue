<template>
  <view class="page">
    <!-- 加载中 -->
    <loading-state v-if="isLoading" />

    <!-- 加载失败 / 类型不符 -->
    <error-message v-else-if="errorMsg" :message="errorMsg" />

    <!-- 故事卡正文 -->
    <view v-else-if="detail" class="content">

      <!-- 顶部轮播图（storyImages 非空时才显示） -->
      <swiper
        v-if="detail.storyImages && detail.storyImages.length > 0"
        class="swiper"
        circular
        indicator-dots
        indicator-color="rgba(255,255,255,0.5)"
        indicator-active-color="#ffffff"
        autoplay
        interval="3000"
      >
        <swiper-item
          v-for="(img, index) in detail.storyImages"
          :key="index"
        >
          <image
            :src="img"
            class="swiper-image"
            mode="aspectFill"
          />
        </swiper-item>
      </swiper>

      <!-- 菜品名称 -->
      <view class="card title-card">
        <text class="dish-name">{{ detail.name }}</text>
        <uni-tag
          text="菜品故事"
          type="default"
          size="small"
          class="name-tag"
          custom-style="background-color:#B03A2E;border-color:#B03A2E;color:#F7F3E8;border-radius:4px;font-weight:600;letter-spacing:2px;"
        />
      </view>

      <!-- 历史典故 -->
      <view v-if="detail.story" class="card">
        <text class="section-label">历史典故</text>
        <text class="section-body">{{ detail.story }}</text>
      </view>

      <!-- 制作技艺（折叠面板） -->
      <view v-if="detail.technique" class="card">
        <view class="collapse-header" @tap="isExpanded = !isExpanded">
          <text class="section-label collapse-label">制作技艺</text>
          <text class="collapse-arrow">{{ isExpanded ? '收起' : '展开' }}</text>
        </view>
        <view v-show="isExpanded" class="collapse-body">
          <text class="section-body">{{ detail.technique }}</text>
        </view>
      </view>

      <!-- 底部：返回详情 -->
      <view class="footer" hover-class="footer--hover">
        <uni-icons type="info" size="16" color="#F7F3E8" />
        <text class="footer-link" @tap="goDetail">返回详情</text>
      </view>

    </view>
  </view>
</template>

<script>
import { pickRouteParam } from '@/shared/utils/route-query.js';
import { exhibitApi } from '@/platform/api.js';
import LoadingState from '@/shared/components/loading-state.vue';
import ErrorMessage from '@/shared/components/error-message.vue';

export default {
  name: 'ExhibitStory',
  components: {
    LoadingState,
    ErrorMessage,
  },
  data() {
    return {
      isLoading: false,
      errorMsg: '',
      detail: null,
      isExpanded: false,
    };
  },
  async onLoad(options) {
    const rawId = pickRouteParam(options, 'id');
    const id = Number(rawId);
    if (!rawId || Number.isNaN(id)) {
      this.errorMsg = '展品 ID 无效';
      return;
    }
    this.isLoading = true;
    try {
      const result = await exhibitApi.getExhibitDetail(id);
      if (!result) {
        this.errorMsg = '未找到对应展品';
        return;
      }
      if (result.type !== 'dish') {
        this.errorMsg = '故事卡仅支持菜品类型';
        return;
      }
      this.detail = result;
    } catch (error) {
      this.errorMsg = error.message || '数据加载失败';
    } finally {
      this.isLoading = false;
    }
  },
  methods: {
    goDetail() {
      if (!this.detail) return;
      uni.navigateBack({
        fail() {
          uni.reLaunch({ url: '/pages/exhibit/list' });
        },
      });
    },
  },
};
</script>

<style scoped>
/*
 * 新中式 · 楚风册页 —— 楚菜文化数字博物馆
 * 色板（style-presets #21）：宣纸米 #F3EEE3 / 松烟墨 #2B2B28 / 印泥朱红 #B03A2E / 黛青 #5B7A6F
 * 楚汉金 #D4AF37：轮播金边、小节界格细线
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

.content {
  padding-bottom: 48rpx;
}

/* 轮播图：两侧留 48rpx 与册页卡对齐，圆角克制 + 极细楚汉金边 */
.swiper {
  display: block;
  width: calc(100% - 96rpx);
  height: 480rpx;
  margin: 28rpx 48rpx 0;
  border: 1rpx solid #D4AF37;
  border-radius: 8rpx;
  overflow: hidden;
  box-sizing: border-box;
  background-color: #EAE3D2;
}

.swiper-image {
  width: 100%;
  height: 100%;
  display: block;
}

/* 册页卡：白页贴于宣纸之上 */
.card {
  background-color: #FFFFFF;
  border: 1rpx solid rgba(43, 43, 40, 0.12);
  border-radius: 8rpx;
  margin: 28rpx 48rpx 0;
  padding: 40rpx 32rpx;
  box-shadow: 0 6rpx 20rpx rgba(43, 43, 40, 0.07);
}

/* 标题卡：下压一截楚汉金顿笔短线 */
.title-card {
  position: relative;
  padding-bottom: 36rpx;
}

.title-card::after {
  content: '';
  position: absolute;
  left: 32rpx;
  bottom: 20rpx;
  width: 56rpx;
  height: 4rpx;
  background-color: #D4AF37;
}

/* 菜品名称行：衬线加粗，松烟墨 */
.dish-name {
  font-family: "Songti SC", "Noto Serif CJK SC", "Source Han Serif SC", "SimSun", serif;
  font-size: 40rpx;
  font-weight: 700;
  color: #2B2B28;
  letter-spacing: 4rpx;
  line-height: 1.4;
  margin-right: 16rpx;
}

.name-tag {
  vertical-align: middle;
  margin: 0;
}

/* 区块标题：衬线加粗 + 楚汉金界格细线，不用旧蓝色左边框 */
.section-label {
  font-family: "Songti SC", "Noto Serif CJK SC", "Source Han Serif SC", "SimSun", serif;
  font-size: 28rpx;
  font-weight: 700;
  color: #2B2B28;
  letter-spacing: 4rpx;
  display: block;
  margin-bottom: 20rpx;
  padding-left: 16rpx;
  padding-bottom: 12rpx;
  border-left: 2rpx solid #D4AF37;
  border-bottom: 1rpx solid rgba(212, 175, 55, 0.35);
  line-height: 1.4;
}

/* 正文：深灰墨色 */
.section-body {
  font-family: "PingFang SC", "Hiragino Sans GB", "Source Han Sans SC", "Noto Sans CJK SC", "Microsoft YaHei", system-ui, sans-serif;
  font-size: 28rpx;
  color: rgba(43, 43, 40, 0.8);
  letter-spacing: 1rpx;
  line-height: 1.8;
  display: block;
}

/* 折叠面板头部：下压细金线兼作折叠面板边框 */
.collapse-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding-bottom: 12rpx;
  border-bottom: 1rpx solid rgba(212, 175, 55, 0.35);
}

.collapse-label {
  margin-bottom: 0;
  padding-bottom: 0;
  border-bottom: none;
}

/* 展开 / 收起：黛青细线小签 */
.collapse-arrow {
  font-family: "Songti SC", "Noto Serif CJK SC", "Source Han Serif SC", "SimSun", serif;
  font-size: 24rpx;
  color: #5B7A6F;
  letter-spacing: 4rpx;
  line-height: 1.4;
  padding: 6rpx 18rpx;
  border: 1rpx solid rgba(91, 122, 111, 0.35);
  border-radius: 4rpx;
  background-color: rgba(91, 122, 111, 0.08);
}

/* 折叠内容区 */
.collapse-body {
  margin-top: 20rpx;
}

/* 底部返回详情：朱红印章按钮，白文，圆角 8rpx（定义在 .card 之后以覆盖白底） */
.footer {
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 28rpx 48rpx 0;
  padding: 28rpx;
  background-color: #B03A2E;
  border: 1rpx solid #B03A2E;
  border-radius: 8rpx;
  box-shadow: inset 0 0 0 2rpx rgba(247, 243, 232, 0.28), 0 6rpx 20rpx rgba(43, 43, 40, 0.07);
}

.footer--hover {
  background-color: #9A3227;
  border-color: #9A3227;
}

.footer-link {
  font-family: "Songti SC", "Noto Serif CJK SC", "Source Han Serif SC", "SimSun", serif;
  font-size: 28rpx;
  font-weight: 600;
  color: #F7F3E8;
  letter-spacing: 6rpx;
  margin-left: 12rpx;
}
</style>
