<template>
  <view class="screen">
    <s-status dark />
    <view class="nav fixed">
      <button class="nav-action" @tap="back"><s-icon name="back" /></button>
      <view class="nav-title"></view>
      <view class="capsule"><view class="capsule-dot"></view><view class="capsule-line"></view><s-icon name="home" /></view>
    </view>

    <scroll-view scroll-y class="app-scroll topless store-scroll">
      <view class="store-hero">
        <view style="height:54px"></view>
        <view class="store-line">
          <view class="store-logo">SG</view>
          <view>
            <text class="store-name">拾光自营旗舰店</text>
            <text class="store-desc">官方正品 · 24 小时发货 · 4.9 分</text>
          </view>
          <button class="small-btn follow-btn">关注</button>
        </view>
        <view class="store-stats">
          <view class="store-stat"><text class="store-stat-num">128万</text><text>粉丝</text></view>
          <view class="store-stat"><text class="store-stat-num">4.9</text><text>服务</text></view>
          <view class="store-stat"><text class="store-stat-num">830</text><text>商品</text></view>
        </view>
      </view>

      <view class="store-body">
        <view class="section chips">
          <text class="chip active">首页</text>
          <text class="chip">新品</text>
          <text class="chip">热销</text>
          <text class="chip">会员价</text>
        </view>

        <view class="section flash-row">
          <view class="flash-panel">
            <text class="flash-title">店铺新人礼</text>
            <text class="tag">满199减30</text>
            <image src="/static/products/cream-serum.png" mode="aspectFill" />
          </view>
          <view class="flash-panel">
            <text class="flash-title">Plus专享</text>
            <text class="tag green">95折起</text>
            <image src="/static/products/roast-coffee.png" mode="aspectFill" />
          </view>
        </view>

        <view class="section">
          <view class="section-head">
            <text class="section-title">店铺热销</text>
            <text class="section-link">更多</text>
          </view>
          <view class="product-grid">
            <s-product-card image="/static/products/cream-serum.png" title="山茶花舒缓精华霜" price="129" sold="2.4k" />
            <s-product-card image="/static/products/roast-coffee.png" title="中深烘咖啡豆" price="79" sold="3.6k" />
          </view>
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

<style scoped>
.store-scroll {
  padding: 0 0 18px;
}

.store-body {
  padding: 0 14px;
}

.follow-btn {
  color: #232b37;
  background: #ffffff;
}
</style>
