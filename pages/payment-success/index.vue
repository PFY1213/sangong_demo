<template>
  <view class="screen">
    <s-status />
    <view class="nav">
      <button class="nav-action" @tap="go('/pages/home/index')"><s-icon name="back" /></button>
      <view class="nav-title">支付成功</view>
      <view class="capsule"><view class="capsule-dot"></view><view class="capsule-line"></view><s-icon name="home" /></view>
    </view>

    <scroll-view scroll-y class="app-scroll no-tab">
      <view class="success-wrap">
        <view class="success-mark"><s-icon name="check" strong /></view>
        <text class="success-title">支付成功</text>
        <text class="success-desc">预计明日 18:00 前送达</text>
        <view class="success-actions">
          <button class="ghost-btn" @tap="go('/pages/orders/index')">查看订单</button>
          <button class="primary-btn" @tap="go('/pages/home/index')">继续逛</button>
        </view>
      </view>

      <view class="section panel summary-list">
        <view class="summary-row"><text>订单编号</text><text class="summary-value">SG202606140081</text></view>
        <view class="summary-row"><text>支付金额</text><s-price value="257" /></view>
        <view class="summary-row"><text>收货地址</text><text>杭州西湖区文三路</text></view>
      </view>

      <view class="section">
        <view class="section-head">
          <text class="section-title">为你推荐</text>
          <text class="section-link">换一批</text>
        </view>
        <view class="product-grid">
          <s-product-card image="/static/products/paper-lamp.png" title="纸艺台灯 暖光阅读" price="139" sold="1.8k" />
          <s-product-card image="/static/products/studio-headset.png" title="轻量降噪耳机" price="239" sold="1.1k" />
        </view>
      </view>
    </scroll-view>
  </view>
</template>

<script setup>
function go(url) {
  uni.navigateTo({ url });
}
</script>
