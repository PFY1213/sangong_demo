<template>
  <view class="screen">
    <view class="home-header"></view>
    <s-status />
    <view class="nav">
      <view class="location"><s-icon name="pin" />杭州</view>
      <view class="search-pill grow" @tap="go('/pages/search/index')">
        <s-icon name="search" />
        <text class="search-text">搜索品质好物</text>
      </view>
      <button class="round-action" @tap="go('/pages/design-system/index')"><s-icon name="bell" /></button>
    </view>

    <scroll-view scroll-y class="app-scroll has-tab">
      <view class="hero-card" @tap="go('/pages/store/index')">
        <view class="hero-copy">
          <text class="tag green">今日上新</text>
          <text class="hero-title">周末生活补给</text>
          <text class="hero-desc">精选护肤、咖啡、家居好物，满 199 减 30。</text>
          <button class="small-btn hero-button">去逛逛 <s-icon name="chevron" /></button>
        </view>
        <image class="hero-image" src="/static/products/hero-market.png" mode="aspectFill" />
      </view>

      <view class="section quick-grid">
        <view class="quick-item" @tap="go('/pages/search/index')"><view class="quick-icon"><s-icon name="fire" /></view><text>限时秒杀</text></view>
        <view class="quick-item green" @tap="go('/pages/coupons/index')"><view class="quick-icon"><s-icon name="ticket" /></view><text>领券中心</text></view>
        <view class="quick-item blue" @tap="go('/pages/logistics/index')"><view class="quick-icon"><s-icon name="truck" /></view><text>次日达</text></view>
        <view class="quick-item gold" @tap="go('/pages/store/index')"><view class="quick-icon"><s-icon name="store" /></view><text>品牌馆</text></view>
        <view class="quick-item" @tap="go('/pages/search/index')"><view class="quick-icon"><s-icon name="package" /></view><text>新品</text></view>
      </view>

      <view class="section">
        <view class="section-head">
          <text class="section-title">限时快抢</text>
          <text class="section-link" @tap="go('/pages/search/index')">更多</text>
        </view>
        <view class="flash-row">
          <view class="flash-panel" @tap="go('/pages/detail/index')">
            <text class="flash-title">山茶花精华霜</text>
            <view class="countdown"><text>02</text>:<text>18</text>:<text>45</text></view>
            <s-price value="129" />
            <image src="/static/products/cream-serum.png" mode="aspectFill" />
          </view>
          <view class="mini-rank">
            <view class="rank-item" @tap="go('/pages/search/index')">
              <image src="/static/products/roast-coffee.png" mode="aspectFill" />
              <view><text class="rank-title">咖啡囤货</text><text class="rank-desc">第二件半价</text></view>
            </view>
            <view class="rank-item" @tap="go('/pages/search/index')">
              <image src="/static/products/fresh-oranges.png" mode="aspectFill" />
              <view><text class="rank-title">生鲜直达</text><text class="rank-desc">48 小时送达</text></view>
            </view>
          </view>
        </view>
      </view>

      <view class="section">
        <view class="section-head">
          <text class="section-title">猜你喜欢</text>
          <text class="section-link">换一批</text>
        </view>
        <view class="product-grid">
          <s-product-card image="/static/products/city-sneaker.png" title="城市轻跑鞋 云感回弹" price="299" sold="已售 8k" detail-url="/pages/sku/index" />
          <s-product-card image="/static/products/commute-bag.png" title="轻量通勤托特包 大容量" price="169" sold="已售 3k" />
          <s-product-card image="/static/products/paper-lamp.png" title="纸艺台灯 暖光阅读" price="139" sold="已售 1.8k" />
          <s-product-card image="/static/products/studio-headset.png" title="Studio 轻量降噪耳机" price="239" sold="已售 1.1k" />
        </view>
      </view>
    </scroll-view>

    <s-tabbar active="home" />
  </view>
</template>

<script setup>
function go(url) {
  uni.navigateTo({ url });
}
</script>

<style scoped>
.hero-button {
  margin-top: 13px;
}
</style>
