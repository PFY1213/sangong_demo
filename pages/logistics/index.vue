<template>
  <view class="screen">
    <s-status />
    <view class="nav">
      <button class="nav-action" @tap="back"><s-icon name="back" /></button>
      <view class="nav-title">物流详情</view>
      <view class="capsule"><view class="capsule-dot"></view><view class="capsule-line"></view><s-icon name="home" /></view>
    </view>

    <scroll-view scroll-y class="app-scroll no-tab">
      <view class="logistics-head">
        <text class="tag green">运输中</text>
        <text class="logistics-title">预计明日 18:00 前送达</text>
        <text class="logistics-desc">顺丰速运 SF1468273901，包裹已到达杭州转运中心。</text>
      </view>

      <view class="section panel">
        <view class="order-product">
          <image src="/static/products/cream-serum.png" mode="aspectFill" />
          <view>
            <text class="order-product-title">山茶花舒缓精华霜 50ml</text>
            <text class="order-product-desc">订单号 SG202606140081</text>
            <text class="tag blue">共 3 件</text>
          </view>
        </view>
      </view>

      <view class="panel timeline">
        <view class="timeline-item active">
          <text class="timeline-title">到达杭州转运中心</text>
          <text class="timeline-desc">06-14 21:28 包裹正在分拣，准备发往配送站。</text>
        </view>
        <view class="timeline-item">
          <text class="timeline-title">离开华东集散中心</text>
          <text class="timeline-desc">06-14 15:12 运输车辆已发出。</text>
        </view>
        <view class="timeline-item">
          <text class="timeline-title">商家已发货</text>
          <text class="timeline-desc">06-14 11:35 商品完成打包并交付快递。</text>
        </view>
        <view class="timeline-item">
          <text class="timeline-title">订单已支付</text>
          <text class="timeline-desc">06-14 09:46 平台已通知商家处理。</text>
        </view>
      </view>
    </scroll-view>
  </view>
</template>

<script setup>
function back() {
  uni.navigateBack({ delta: 1 });
}
</script>
