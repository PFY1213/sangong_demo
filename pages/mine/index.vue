<template>
  <view class="screen">
    <s-status dark />
    <scroll-view scroll-y class="app-scroll topless">
      <view class="profile-hero">
        <view class="profile-line">
          <text class="avatar">林</text>
          <view>
            <text class="profile-name">林知夏</text>
            <text class="profile-level">黄金会员 · 成长值 3260</text>
          </view>
          <button class="round-action profile-bell"><s-icon name="bell" /></button>
        </view>
        <view class="member-card">
          <view>
            <text class="member-title">Plus 会员</text>
            <text class="member-desc">每月 3 张免邮券，专属 95 折</text>
          </view>
          <button class="small-btn member-btn">续费</button>
        </view>
      </view>

      <view class="section asset-grid">
        <view class="asset-tile"><text class="asset-num">8</text><text>优惠券</text></view>
        <view class="asset-tile"><text class="asset-num">1260</text><text>积分</text></view>
        <view class="asset-tile"><text class="asset-num">3</text><text>收藏</text></view>
        <view class="asset-tile"><text class="asset-num">2</text><text>足迹</text></view>
      </view>

      <view class="section panel">
        <view class="shop-row"><text>我的订单</text><text class="link" @tap="go('/pages/orders/index')">全部订单</text></view>
        <view class="service-grid">
          <view class="service-item"><s-icon name="wallet" /><text>待付款</text></view>
          <view class="service-item"><s-icon name="package" /><text>待发货</text></view>
          <view class="service-item"><s-icon name="truck" /><text>待收货</text></view>
          <view class="service-item"><s-icon name="message" /><text>售后</text></view>
        </view>
      </view>

      <view class="section panel">
        <view class="shop-row"><text>常用服务</text><text class="link">管理</text></view>
        <view class="service-grid">
          <view class="service-item" @tap="go('/pages/coupons/index')"><s-icon name="ticket" /><text>领券</text></view>
          <view class="service-item" @tap="go('/pages/store/index')"><s-icon name="store" /><text>关注店铺</text></view>
          <view class="service-item"><s-icon name="shield" /><text>保障</text></view>
          <view class="service-item"><s-icon name="card" /><text>发票</text></view>
        </view>
      </view>
    </scroll-view>

    <s-tabbar active="mine" />
  </view>
</template>

<script setup>
function go(url) {
  uni.navigateTo({ url });
}
</script>

<style scoped>
.profile-bell {
  margin-left: auto;
  color: #ffffff;
  border-color: rgba(255, 255, 255, 0.3);
  background: rgba(255, 255, 255, 0.16);
}

.member-btn {
  color: #1e2430;
  background: #f5c04e;
}
</style>
