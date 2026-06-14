<template>
  <view class="screen">
    <s-status />
    <view class="nav">
      <button class="nav-action" @tap="back"><s-icon name="back" /></button>
      <view class="nav-title">优惠券中心</view>
      <view class="capsule"><view class="capsule-dot"></view><view class="capsule-line"></view><s-icon name="home" /></view>
    </view>

    <scroll-view scroll-y class="app-scroll no-tab">
      <view class="chips">
        <text class="chip active">可领取</text>
        <text class="chip">我的券包</text>
        <text class="chip">即将过期</text>
      </view>

      <view class="section coupon-list">
        <view v-for="item in coupons" :key="item.title" class="coupon-card" :class="item.type">
          <view class="coupon-value" :style="{ color: item.color }">
            <text class="coupon-num">{{ item.value }}</text>
            <text class="coupon-limit">{{ item.limit }}</text>
          </view>
          <view>
            <text class="coupon-title">{{ item.title }}</text>
            <text class="coupon-desc">{{ item.desc }}</text>
          </view>
          <button class="small-btn" :style="{ background: item.buttonColor || '#232b37' }">{{ item.action }}</button>
        </view>
      </view>
    </scroll-view>
  </view>
</template>

<script setup>
const coupons = [
  { value: "30", limit: "满199可用", title: "全场通用券", desc: "除特殊商品外可用，有效期 7 天。", action: "领取", color: "#ee4758" },
  { value: "20", limit: "新人专享", title: "新人首单礼", desc: "新用户首单可用，可与店铺券叠加。", action: "领取", color: "#ee4758" },
  { value: "95", limit: "会员折扣", title: "Plus 会员 95 折", desc: "会员专区商品可用，每月自动发放。", action: "去使用", color: "#10b981", buttonColor: "#10b981" },
  { value: "免", limit: "运费券", title: "Plus 免邮券", desc: "单笔订单满 59 元可用，全国大部分地区包邮。", action: "领取", color: "#3f74e8", buttonColor: "#3f74e8" },
];

function back() {
  uni.navigateBack({ delta: 1 });
}
</script>
