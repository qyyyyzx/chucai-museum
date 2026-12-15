<template>
  <view class="page">
    <!-- 加载中 -->
    <loading-state v-if="isLoading" />

    <!-- 加载失败 -->
    <error-message v-else-if="errorMsg" :message="errorMsg" />

    <!-- 菜品详情 -->
    <view v-else-if="detail && detail.type === 'dish'" class="content">
      <!-- 顶部大图：册页插图位，两侧留白与册页卡对齐 -->
      <view class="hero-wrap">
        <image
          v-if="detail.image && !imageError"
          :src="detail.image"
          class="hero-image"
          mode="widthFix"
          @error="imageError = true"
        />
      </view>

      <!-- 基本信息卡片 -->
      <view class="card title-card">
        <text class="title">{{ detail.name }}</text>
      </view>

      <!-- 历史渊源 -->
      <view v-if="detail.history" class="card">
        <text class="section-label">历史渊源</text>
        <text class="section-body">{{ detail.history }}</text>
      </view>

      <!-- 烹饪做法 -->
      <view v-if="detail.method" class="card">
        <text class="section-label">烹饪做法</text>
        <text class="section-body">{{ detail.method }}</text>
      </view>

      <!-- 食材列表 -->
      <view v-if="detail.ingredients && detail.ingredients.length > 0" class="card">
        <text class="section-label">主要食材</text>
        <view class="ingredients-wrap">
          <uni-tag
            v-for="(item, index) in detail.ingredients"
            :key="index"
            :text="item"
            type="default"
            size="normal"
            class="ingredient-tag"
            custom-style="background-color:rgba(176,58,46,0.05);border-color:#B03A2E;color:#B03A2E;border-radius:4px;font-weight:600;letter-spacing:1px;"
          />
        </view>
      </view>

      <!-- 查看故事入口 -->
      <view class="card story-btn" hover-class="story-btn--hover" @tap="goStory">
        <uni-icons type="book" size="18" color="#F7F3E8" />
        <text class="story-btn-text">查看故事</text>
      </view>
    </view>

    <!-- 名厨详情 -->
    <view v-else-if="detail && detail.type === 'chef'" class="content">
      <!-- 顶部照片：册页插图位，两侧留白与册页卡对齐 -->
      <view class="hero-wrap">
        <image
          v-if="detail.photo && !imageError"
          :src="detail.photo"
          class="hero-image"
          mode="widthFix"
          @error="imageError = true"
        />
      </view>

      <!-- 基本信息卡片 -->
      <view class="card title-card">
        <text class="title">{{ detail.name }}</text>
      </view>

      <!-- 简介 -->
      <view v-if="detail.bio" class="card">
        <text class="section-label">名厨简介</text>
        <text class="section-body">{{ detail.bio }}</text>
      </view>

      <!-- 代表菜品 -->
      <view v-if="detail.signatureDishes && detail.signatureDishes.length > 0" class="card">
        <text class="section-label">代表菜品</text>
        <view class="ingredients-wrap">
          <uni-tag
            v-for="(dish, index) in detail.signatureDishes"
            :key="index"
            :text="dish"
            type="default"
            size="normal"
            class="ingredient-tag"
            custom-style="background-color:rgba(176,58,46,0.05);border-color:#B03A2E;color:#B03A2E;border-radius:4px;font-weight:600;letter-spacing:1px;"
          />
        </view>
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
  name: 'ExhibitDetail',
  components: {
    LoadingState,
    ErrorMessage,
  },
  data() {
    return {
      isLoading: false,
      errorMsg: '',
      detail: null,
      imageError: false,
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
      this.detail = result;
    } catch (error) {
      this.errorMsg = error.message || '数据加载失败';
    } finally {
      this.isLoading = false;
    }
  },
  methods: {
    goStory() {
      if (!this.detail) return;
      uni.navigateTo({
        url: `/pages/exhibit/story?id=${this.detail.id}`,
      });
    },
  },
};
</script>

<style scoped>
/*
 * 新中式 · 楚风册页 —— 楚菜文化数字博物馆
 * 色板（style-presets #21）：宣纸米 #F3EEE3 / 松烟墨 #2B2B28 / 印泥朱红 #B03A2E / 黛青 #5B7A6F
 * 楚汉金 #D4AF37：标题顿笔短线、小节界格细线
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

/* 顶部大图：两侧留 48rpx 与册页卡对齐，外框与册页卡同制 */
.hero-wrap {
  padding: 32rpx 48rpx 0;
}

.hero-image {
  width: 100%;
  display: block;
  border: 1rpx solid rgba(43, 43, 40, 0.12);
  border-radius: 8rpx;
  background-color: #EAE3D2;
  box-shadow: 0 6rpx 20rpx rgba(43, 43, 40, 0.07);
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

.title {
  font-family: "Songti SC", "Noto Serif CJK SC", "Source Han Serif SC", "SimSun", serif;
  font-size: 40rpx;
  font-weight: 700;
  color: #2B2B28;
  letter-spacing: 4rpx;
  line-height: 1.4;
}

/* 小节标题：衬线加粗 + 楚汉金界格细线，不用旧蓝色左边框 */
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

.section-body {
  font-family: "PingFang SC", "Hiragino Sans GB", "Source Han Sans SC", "Noto Sans CJK SC", "Microsoft YaHei", system-ui, sans-serif;
  font-size: 28rpx;
  color: rgba(43, 43, 40, 0.8);
  letter-spacing: 1rpx;
  line-height: 1.8;
  display: block;
}

/* 标签组：衬线字体栈由容器继承给 uni-tag 文字 */
.ingredients-wrap {
  display: flex;
  flex-wrap: wrap;
  gap: 16rpx;
  font-family: "Songti SC", "Noto Serif CJK SC", "Source Han Serif SC", "SimSun", serif;
}

.ingredient-tag {
  margin: 0;
}

/* 查看故事：朱红印章按钮，白文，圆角 8rpx（定义在 .card 之后以覆盖白底） */
.story-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 28rpx;
  background-color: #B03A2E;
  border: 1rpx solid #B03A2E;
  border-radius: 8rpx;
  box-shadow: inset 0 0 0 2rpx rgba(247, 243, 232, 0.28), 0 6rpx 20rpx rgba(43, 43, 40, 0.07);
}

.story-btn--hover {
  background-color: #9A3227;
  border-color: #9A3227;
}

.story-btn-text {
  font-family: "Songti SC", "Noto Serif CJK SC", "Source Han Serif SC", "SimSun", serif;
  font-size: 28rpx;
  font-weight: 600;
  color: #F7F3E8;
  letter-spacing: 6rpx;
  margin-left: 12rpx;
}
</style>
