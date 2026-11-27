<template>
  <view class="page">
    <!-- 顶部卷轴 Tab：菜品 / 名厨 -->
    <view class="tab-bar">
      <view
        class="tab-item"
        :class="{ active: activeTab === 'dish' }"
        @tap="activeTab = 'dish'"
      >
        <text>菜品</text>
      </view>
      <view
        class="tab-item"
        :class="{ active: activeTab === 'chef' }"
        @tap="activeTab = 'chef'"
      >
        <text>名厨</text>
      </view>
    </view>

    <!-- 加载状态提示 -->
    <view v-if="isRefreshing" class="refresh-tip">
      <uni-icons type="refresh" size="20" color="#5B7A6F" />
      <text class="refresh-text">正在刷新...</text>
    </view>

    <view v-if="isLoading" class="refresh-tip">
      <uni-icons type="refresh" size="20" color="#5B7A6F" />
      <text class="refresh-text">加载中...</text>
    </view>

    <!-- 核心列表：楚风册页卡片 -->
    <view v-if="!isLoading && list.length > 0" class="list-wrap">
      <view
        v-for="item in list"
        :key="item.id"
        class="classic-card"
        hover-class="classic-card--hover"
        @click="goDetail(item.id)"
      >
        <!-- 左：月洞窗正圆图，楚汉金描边 -->
        <view class="card-moon">
          <image class="card-img" :src="item.image" mode="aspectFill" />
        </view>

        <!-- 右：菜名 / 摘要 / 印章与箭头 三行 -->
        <view class="card-body">
          <text class="card-title">{{ item.name }}</text>
          <text v-if="item.summary" class="card-summary">{{ item.summary }}</text>
          <view class="card-foot">
            <view class="card-seal">
              <text class="card-seal-text">{{ item.type === 'dish' ? '菜品' : '名厨' }}</text>
            </view>
            <uni-icons type="right" size="16" color="rgba(43,43,40,0.35)" />
          </view>
        </view>
      </view>

      <!-- 底部加载更多提示 -->
      <view v-if="isLoadingMore" class="bottom-tip">
        <uni-icons type="refresh" size="16" color="#5B7A6F" />
        <text class="bottom-tip-text">加载中...</text>
      </view>
      <view v-else-if="!hasMore && list.length > 0" class="bottom-tip">
        <text class="bottom-tip-text">没有更多了</text>
      </view>
    </view>

    <!-- 空状态：淡墨图标 + 极细圆圈修饰 -->
    <view v-else-if="!isLoading" class="empty-state">
      <view class="empty-ring">
        <uni-icons type="info" size="60" color="rgba(43,43,40,0.35)" />
      </view>
      <text class="empty-text">暂无数据</text>
    </view>
  </view>
</template>

<script>
import { exhibitApi } from '@/platform/api.js';

export default {
  name: 'ExhibitList',
  data() {
    return {
      activeTab: 'dish',
      isRefreshing: false,
      isLoading: false,
      isLoadingMore: false,
      list: [],
      total: 0,
      hasMore: false,
      page: 1,
      pageSize: 10,
    };
  },
  watch: {
    activeTab() {
      this.page = 1;
      this.list = [];
      this.loadData();
    },
  },
  onLoad() {
    this.loadData();
  },
  onPullDownRefresh() {
    this.refreshData();
  },
  onReachBottom() {
    this.loadMore();
  },
  methods: {
    /**
     * 从 exhibitApi 加载展品列表（第一页，覆盖当前列表）
     * mock 返回的菜品字段含 history，名厨含 bio，统一映射为 summary
     */
    async loadData() {
      this.isLoading = true;
      try {
        const result = await exhibitApi.getExhibitList({
          type: this.activeTab,
          page: this.page,
          pageSize: this.pageSize,
        });
        const mapped = (result.list || []).map((item) => ({
          id: item.id,
          name: item.name || '',
          summary: item.summary || item.history || item.bio || '',
          image: item.image || item.photo || '',
          type: item.type || this.activeTab,
        }));
        this.list = mapped;
        this.total = result.total || 0;
        this.hasMore = result.hasMore || false;
      } catch (error) {
        uni.showToast({ title: error.message || '数据加载失败', icon: 'none' });
        this.list = [];
      } finally {
        this.isLoading = false;
      }
    },
    /**
     * 加载下一页数据，追加到列表末尾
     * 防止重复请求：isLoadingMore 为 true 或 hasMore 为 false 时直接返回
     */
    async loadMore() {
      if (this.isLoadingMore || !this.hasMore || this.isLoading) {
        return;
      }
      this.isLoadingMore = true;
      const nextPage = this.page + 1;
      try {
        const result = await exhibitApi.getExhibitList({
          type: this.activeTab,
          page: nextPage,
          pageSize: this.pageSize,
        });
        const mapped = (result.list || []).map((item) => ({
          id: item.id,
          name: item.name || '',
          summary: item.summary || item.history || item.bio || '',
          image: item.image || item.photo || '',
          type: item.type || this.activeTab,
        }));
        this.list = this.list.concat(mapped);
        this.page = nextPage;
        this.total = result.total || 0;
        this.hasMore = result.hasMore || false;
      } catch (error) {
        uni.showToast({ title: error.message || '加载失败', icon: 'none' });
      } finally {
        this.isLoadingMore = false;
      }
    },
    goDetail(id) {
      uni.navigateTo({
        url: `/pages/exhibit/detail?id=${id}`,
      });
    },
    async refreshData() {
      this.isRefreshing = true;
      this.page = 1;
      try {
        const result = await exhibitApi.getExhibitList({
          type: this.activeTab,
          page: 1,
          pageSize: this.pageSize,
        });
        const mapped = (result.list || []).map((item) => ({
          id: item.id,
          name: item.name || '',
          summary: item.summary || item.history || item.bio || '',
          image: item.image || item.photo || '',
          type: item.type || this.activeTab,
        }));
        this.list = mapped;
        this.total = result.total || 0;
        this.hasMore = result.hasMore || false;
        uni.showToast({ title: '刷新成功', icon: 'success' });
      } catch (error) {
        uni.showToast({ title: error.message || '刷新失败', icon: 'none' });
      } finally {
        this.isRefreshing = false;
        uni.stopPullDownRefresh();
      }
    },
  },
};
</script>

<style scoped>
/*
 * 新中式 · 楚风册页 —— 楚菜文化数字博物馆
 * 色板（style-presets #21）：宣纸米 #F3EEE3 / 松烟墨 #2B2B28 / 印泥朱红 #B03A2E / 黛青 #5B7A6F
 * 楚汉金 #D4AF37：月洞窗描金、顿笔激活线、界格细线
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

/* 卷轴 tab：衬线大字，选中态配顿笔金线 */
.tab-bar {
  display: flex;
  background-color: transparent;
  border-top: 2rpx solid #D4AF37;
  border-bottom: 1rpx solid rgba(43, 43, 40, 0.25);
}

.tab-item {
  flex: 1;
  display: flex;
  justify-content: center;
  align-items: center;
  height: 104rpx;
  font-size: 32rpx;
  color: rgba(43, 43, 40, 0.38);
  font-family: "Songti SC", "Noto Serif CJK SC", "Source Han Serif SC", "SimSun", serif;
  letter-spacing: 8rpx;
  position: relative;
}

/* 双 tab 之间的界格细线 */
.tab-item:nth-child(2)::before {
  content: '';
  position: absolute;
  left: 0;
  top: 50%;
  transform: translateY(-50%);
  width: 1rpx;
  height: 36rpx;
  background-color: rgba(43, 43, 40, 0.2);
}

.tab-item.active {
  color: #2B2B28;
  font-weight: 700;
}

/* 顿笔金线：两端出锋；不支持 clip-path 时退化为短横线 */
.tab-item.active::after {
  content: '';
  position: absolute;
  bottom: 18rpx;
  left: 50%;
  transform: translateX(-50%);
  width: 76rpx;
  height: 6rpx;
  background-color: #D4AF37;
  clip-path: polygon(12% 0, 88% 0, 100% 50%, 88% 100%, 12% 100%, 0 50%);
}

.refresh-tip {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 18rpx 0;
  background-color: rgba(91, 122, 111, 0.14);
  border-bottom: 1rpx solid rgba(91, 122, 111, 0.3);
}

.refresh-text {
  margin-left: 10rpx;
  font-size: 24rpx;
  color: #5B7A6F;
  letter-spacing: 4rpx;
}

.list-wrap {
  padding: 32rpx 48rpx 40rpx;
}

/* 册页卡片：白页贴于宣纸之上，纯 Flex 左右排布 */
.classic-card {
  display: flex;
  flex-direction: row;
  align-items: center;
  background-color: #FFFFFF;
  border: 1rpx solid rgba(43, 43, 40, 0.12);
  border-radius: 8rpx;
  padding: 40rpx 32rpx;
  margin-bottom: 28rpx;
  box-shadow: 0 6rpx 20rpx rgba(43, 43, 40, 0.07);
}

.classic-card--hover {
  background-color: #FBF8EF;
}

/* 月洞窗：140rpx 正圆图 + 楚汉金描边 */
.card-moon {
  flex-shrink: 0;
  margin-right: 28rpx;
}

.card-img {
  display: block;
  width: 140rpx;
  height: 140rpx;
  border-radius: 50%;
  border: 2rpx solid #D4AF37;
  background-color: #EAE3D2;
}

/* 右侧三行：菜名 / 摘要 / 印章与箭头 */
.card-body {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
}

.card-title {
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

.card-summary {
  margin-top: 10rpx;
  font-size: 26rpx;
  font-family: "PingFang SC", "Hiragino Sans GB", "Source Han Sans SC", "Noto Sans CJK SC", "Microsoft YaHei", system-ui, sans-serif;
  color: rgba(43, 43, 40, 0.55);
  line-height: 1.6;
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 2;
  overflow: hidden;
}

/* 第三行：左印章、右箭头 */
.card-foot {
  margin-top: 18rpx;
  display: flex;
  flex-direction: row;
  align-items: center;
  justify-content: space-between;
}

/* 手绘朱砂印章：朱红底、白文、近直角、内框刻线 */
.card-seal {
  background-color: #B03A2E;
  border-radius: 2rpx;
  padding: 8rpx 10rpx 8rpx 16rpx;
  box-shadow: inset 0 0 0 2rpx rgba(247, 243, 232, 0.35);
}

.card-seal-text {
  font-family: "Songti SC", "Noto Serif CJK SC", "Source Han Serif SC", "SimSun", serif;
  font-size: 22rpx;
  font-weight: 600;
  color: #F7F3E8;
  letter-spacing: 6rpx;
  line-height: 1.4;
}

/* 底部提示：金线界格夹小字 */
.bottom-tip {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 40rpx 0 16rpx;
}

.bottom-tip::before,
.bottom-tip::after {
  content: '';
  width: 56rpx;
  height: 1rpx;
  background-color: rgba(212, 175, 55, 0.6);
}

.bottom-tip::before {
  margin-right: 16rpx;
}

.bottom-tip::after {
  margin-left: 16rpx;
}

.bottom-tip-text {
  margin: 0 8rpx;
  font-size: 24rpx;
  color: rgba(43, 43, 40, 0.5);
  letter-spacing: 4rpx;
}

/* 空状态：极细圆圈修饰 + 淡墨图标 + 大面积留白 */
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
