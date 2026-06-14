<template>
  <view class="screen">
    <s-status />
    <view class="nav fixed">
      <button class="nav-action" @tap="back"><s-icon name="back" /></button>
      <view class="nav-title"></view>
      <view class="capsule"><view class="capsule-dot"></view><view class="capsule-line"></view><s-icon name="home" /></view>
    </view>

    <scroll-view scroll-y class="detail-scroll">
      <view class="detail-photo">
        <image src="/static/products/cream-serum.png" mode="aspectFill" />
        <text class="photo-indicator">1 / 5</text>
      </view>
      <view class="detail-sheet">
        <view class="detail-title">
          <view class="detail-row">
            <s-price value="129" />
            <text class="tag">会员省 ¥20</text>
          </view>
          <text class="detail-name">山茶花舒缓精华霜 50ml 深润保湿修护屏障</text>
          <view class="detail-row">
            <text class="muted" style="font-size:12px">已售 2.4k · 好评率 98%</text>
            <view class="tag green"><s-icon name="shield" /><text>正品保障</text></view>
          </view>
        </view>

        <view class="service-strip"><text>优惠</text><text class="service-value">满 199 减 30 · 新人券 ¥20</text><s-icon name="chevron" /></view>
        <view class="service-strip"><text>配送</text><text class="service-value">杭州有货，预计明日送达</text><s-icon name="chevron" /></view>

        <view class="review-line">
          <view class="detail-row">
            <text class="section-title">买家评价 4.9</text>
            <text class="link">查看全部</text>
          </view>
          <view class="review-user" style="margin-top:10px">
            <text class="avatar">林</text>
            <text>林小姐</text>
            <text class="tag blue">回购用户</text>
          </view>
          <text class="review-text">肤感很清爽，换季用也不刺，包装和物流都很稳。</text>
        </view>
      </view>
    </scroll-view>

    <view class="detail-cta">
      <view class="detail-tools">
        <view class="tool-mini" @tap="go('/pages/store/index')"><s-icon name="store" /><text>店铺</text></view>
        <view class="tool-mini"><s-icon name="message" /><text>客服</text></view>
        <view class="tool-mini"><s-icon name="heart" /><text>收藏</text></view>
      </view>
      <view class="cta-buttons">
        <button class="primary-btn dark" @tap="go('/pages/sku/index')">加购物车</button>
        <button class="primary-btn" @tap="go('/pages/checkout/index')">立即买</button>
      </view>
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
