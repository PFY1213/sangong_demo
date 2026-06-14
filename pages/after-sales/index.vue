<template>
  <view class="screen">
    <s-status />
    <view class="nav">
      <button class="nav-action" @tap="back"><s-icon name="back" /></button>
      <view class="nav-title">申请售后</view>
      <view class="capsule"><view class="capsule-dot"></view><view class="capsule-line"></view><s-icon name="home" /></view>
    </view>

    <scroll-view scroll-y class="app-scroll with-cta">
      <view class="panel">
        <view class="order-product">
          <image src="/static/products/cream-serum.png" mode="aspectFill" />
          <view>
            <text class="order-product-title">山茶花舒缓精华霜 50ml</text>
            <text class="order-product-desc">清爽型 · 可退数量 1</text>
            <text class="tag green">支持 7 天无忧</text>
          </view>
        </view>
      </view>

      <view class="section after-panel panel">
        <text class="after-title">售后类型</text>
        <view class="reason-list">
          <view class="reason-row"><text>仅退款</text><s-icon name="chevron" /></view>
          <view class="reason-row active"><text>退货退款</text><s-icon name="check" /></view>
        </view>
      </view>

      <view class="section after-panel panel">
        <text class="after-title">退款原因</text>
        <view class="reason-row"><text>商品破损 / 少件</text><s-icon name="chevron" /></view>
      </view>

      <view class="section after-panel panel">
        <text class="after-title">补充说明</text>
        <view class="form-row"><text class="muted">请描述问题，帮助商家更快处理</text></view>
        <view style="height:10px"></view>
        <view class="upload-grid">
          <view class="upload-tile"><s-icon name="camera" /></view>
          <view class="upload-tile"></view>
          <view class="upload-tile"></view>
          <view class="upload-tile"></view>
        </view>
      </view>

      <view class="section panel summary-list">
        <view class="summary-row"><text>退款金额</text><s-price value="129" /></view>
        <view class="summary-row"><text>退回方式</text><text class="summary-value">原路退回</text></view>
      </view>
    </scroll-view>

    <view class="bottom-checkout">
      <view class="checkout-copy">
        <text class="checkout-title">资料完整后提交</text>
        <text class="checkout-subtitle">预计 24 小时内审核</text>
      </view>
      <button class="primary-btn" @tap="go('/pages/orders/index')">提交申请</button>
    </view>
  </view>
</template>

<script setup>
function back() {
  uni.navigateBack({ delta: 1 });
}

function go(url) {
  uni.navigateTo({ url });
}
</script>
