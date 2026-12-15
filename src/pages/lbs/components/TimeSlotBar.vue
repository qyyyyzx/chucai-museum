<template>
  <view class="timeslot-bar">
    <scroll-view
      scroll-x
      class="scroll-wrap"
      :show-scrollbar="false"
    >
      <view class="inner">
        <view
          v-for="item in TIME_SLOT_LIST"
          :key="item.slot"
          class="slot-item"
          :class="{ 'slot-item--active': item.slot === modelValue }"
          @click="handleClick(item.slot)"
        >
          <!-- info 图标：绝对定位在卡片右上角，点击阻止冒泡并触发 detail emit -->
          <view class="slot-info-icon" @click.stop="handleDetailClick(item.slot)">
            <uni-icons type="info" size="14" color="#999999" />
          </view>

          <!-- 上行：名称 + 别名 -->
          <text class="slot-name">{{ item.name }} · {{ item.alias }}</text>
          <!-- 下行：时段 -->
          <text class="slot-period">{{ item.period }}</text>
          <!-- 选中态底部指示线 -->
          <view v-if="item.slot === modelValue" class="slot-indicator" />
        </view>
      </view>
    </scroll-view>
  </view>
</template>

<script>
import { TIME_SLOT_LIST } from '@/modules/lbs/domain/time-slots.js';

/**
 * 时间轴子组件 - 荆州十二时辰选择条
 *
 * @description
 * 横向可滚动的时辰选择条，展示十二时辰列表，支持选中态高亮。
 * 数据来自 domain 层的 TIME_SLOT_LIST，不在组件内硬编码。
 * 每个时辰卡片右上角有 info 图标，点击可触发 detail 事件查看文化介绍。
 *
 * @example
 * <TimeSlotBar
 *   :modelValue="currentSlot"
 *   @change="onSlotChange"
 *   @detail="onSlotDetail"
 * />
 *
 * @props
 * - modelValue {string} 当前选中的时辰 slot 标识（如 'wu'）
 *
 * @emits
 * - change {string} 用户点击新时辰时触发，参数为新的 slot 字符串
 * - detail {string} 用户点击时辰卡片右上角 info 图标时触发，参数为对应的 slot 字符串
 */
export default {
  name: 'TimeSlotBar',

  props: {
    /**
     * 当前选中的时辰 slot 标识
     * 取值范围：zi / chou / yin / mao / chen / si / wu / wei / shen / you / xu / hai
     */
    modelValue: {
      type: String,
      required: true,
    },
  },

  emits: ['change', 'detail'],

  data() {
    return {
      /**
       * 十二时辰完整信息列表，来自 domain 层，不可在此修改
       * @type {import('@/modules/lbs/domain/time-slots.js').TimeSlotInfo[]}
       */
      TIME_SLOT_LIST,
    };
  },

  methods: {
    /**
     * 处理时辰点击事件
     * 若点击的是当前已选中的时辰，不重复触发 change 事件
     * @param {string} slot - 被点击的时辰 slot 标识
     */
    handleClick(slot) {
      if (slot === this.modelValue) {
        return;
      }
      this.$emit('change', slot);
    },

    /**
     * 处理 info 图标点击事件
     * 触发 detail 事件通知父组件打开时辰文化介绍弹窗
     * 图标上已通过 @click.stop 阻止冒泡，不会同时触发卡片的 change 事件
     * @param {string} slot - 被点击的时辰 slot 标识
     */
    handleDetailClick(slot) {
      this.$emit('detail', slot);
    },
  },
};
</script>

<style scoped>
/*
 * 新中式 · 楚风册页 —— 楚菜文化数字博物馆
 * 色板（style-presets #21）：宣纸米 #F3EEE3 / 松烟墨 #2B2B28 / 印泥朱红 #B03A2E / 黛青 #5B7A6F
 * 楚汉金 #D4AF37：顶部金线、选中态顿笔线
 * 半透明色均由以上 token 推导，不新增色相
 */

/* 外层容器：宣纸米底，顶部金线 + 底部界格细线分隔内容区 */
.timeslot-bar {
  background-color: #F3EEE3;
  border-top: 2rpx solid #D4AF37;
  border-bottom: 1rpx solid rgba(43, 43, 40, 0.25);
  box-shadow: 0 2rpx 8rpx rgba(43, 43, 40, 0.06);
}

/* scroll-view 需要显式设置宽度才能横向滚动 */
.scroll-wrap {
  width: 100%;
  white-space: nowrap;
}

/* 内部行容器：flex 布局，不换行，保证横向滚动 */
.inner {
  display: inline-flex;
  flex-direction: row;
  align-items: stretch;
  padding: 0 8rpx;
}

/* 单个时辰卡片：顶部留出独立图标区（padding-top 覆盖图标高度），宽度稳定不压缩 */
.slot-item {
  display: inline-flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  box-sizing: border-box;
  padding: 56rpx 24rpx 16rpx;
  position: relative;
  min-width: 180rpx;
  cursor: pointer;
}

/* 时辰之间的界格细线：绝对定位伪元素，不参与横向滚动布局 */
.slot-item::before {
  content: '';
  position: absolute;
  left: 0;
  top: 50%;
  transform: translateY(-50%);
  width: 1rpx;
  height: 36rpx;
  background-color: rgba(43, 43, 40, 0.2);
}

/* 首个时辰不画左界格 */
.slot-item:first-child::before {
  display: none;
}

/* info 图标容器：绝对定位在卡片右上角独立区域，宣纸米底色做视觉隔离，不遮挡文字 */
.slot-info-icon {
  position: absolute;
  top: 8rpx;
  right: 8rpx;
  width: 36rpx;
  height: 36rpx;
  padding: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  box-sizing: border-box;
  border-radius: 50%;
  background-color: #F3EEE3;
  z-index: 1;
  line-height: 1;
  cursor: pointer;
}

/* 上行：时辰名称 + 别名，衬线字 + 松烟墨；右侧留白避开右上角图标 */
.slot-name {
  font-family: "Songti SC", "Noto Serif CJK SC", "Source Han Serif SC", "SimSun", serif;
  font-size: 26rpx;
  color: #2B2B28;
  letter-spacing: 2rpx;
  line-height: 1.4;
  white-space: nowrap;
  padding-right: 12rpx;
  margin-top: 4rpx;
}

/* 下行：时段范围，灰墨小字 */
.slot-period {
  font-size: 22rpx;
  color: rgba(43, 43, 40, 0.5);
  letter-spacing: 2rpx;
  margin-top: 6rpx;
  white-space: nowrap;
  line-height: 1.4;
}

/* 选中态：松烟墨加粗 */
.slot-item--active .slot-name {
  color: #2B2B28;
  font-weight: 700;
}

.slot-item--active .slot-period {
  color: #5B7A6F;
}

/* 选中态底部楚汉金顿笔线：两端出锋；不支持 clip-path 时退化为直细线 */
.slot-indicator {
  position: absolute;
  bottom: 0;
  left: 20rpx;
  right: 20rpx;
  height: 6rpx;
  background-color: #D4AF37;
  clip-path: polygon(12% 0, 88% 0, 100% 50%, 88% 100%, 12% 100%, 0 50%);
}
</style>
