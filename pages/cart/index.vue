<template>
  <view class="screen">
    <s-status />
    <view class="nav">
      <view class="nav-title">购物车</view>
      <view class="capsule"><view class="capsule-dot"></view><view class="capsule-line"></view><s-icon name="home" /></view>
    </view>

    <scroll-view scroll-y class="app-scroll cart-scroll">
      <view class="section-head">
        <text class="section-title">共 4 件商品</text>
        <text class="section-link">管理</text>
      </view>

      <view class="cart-list">
        <view class="cart-card">
          <view class="shop-row"><view class="inline-title"><s-icon name="store" /><text>拾光自营旗舰店</text></view><s-icon name="chevron" /></view>
          <view class="cart-item" v-for="item in mainItems" :key="item.title">
            <view class="check"><s-icon name="check" /></view>
            <image :src="item.image" mode="aspectFill" />
            <view>
              <text class="cart-info-title">{{ item.title }}</text>
              <text class="cart-info-spec">{{ item.spec }}</text>
              <view class="cart-bottom">
                <s-price :value="item.price" />
                <view class="quantity"><button><s-icon name="minus" /></button><text>{{ item.count }}</text><button><s-icon name="plus" /></button></view>
              </view>
            </view>
          </view>
        </view>

        <view class="cart-card">
          <view class="shop-row"><view class="inline-title"><s-icon name="store" /><text>城市运动馆</text></view><s-icon name="chevron" /></view>
          <view class="cart-item">
            <view class="check"><s-icon name="check" /></view>
            <image src="/static/products/city-sneaker.png" mode="aspectFill" />
            <view>
              <text class="cart-info-title">城市轻跑鞋 云感回弹</text>
              <text class="cart-info-spec">米白 · 39码</text>
              <view class="cart-bottom">
                <s-price value="299" />
                <view class="quantity"><button><s-icon name="minus" /></button><text>1</text><button><s-icon name="plus" /></button></view>
              </view>
            </view>
          </view>
        </view>
      </view>
    </scroll-view>

    <view class="bottom-checkout tab-offset">
      <view class="checkout-copy">
        <text class="checkout-title">已优惠 ¥50</text>
        <view class="checkout-subtitle inline-title">合计 <s-price value="507" /></view>
      </view>
      <button class="primary-btn" @tap="go('/pages/checkout/index')">去结算 4</button>
    </view>

    <s-tabbar active="cart" />
  </view>
</template>

<script setup>
const mainItems = [
  { title: "山茶花舒缓精华霜 50ml", spec: "清爽型 · 1件", price: "129", count: 1, image: "/static/products/cream-serum.png" },
  { title: "中深烘咖啡豆 250g", spec: "坚果风味 · 2件", price: "79", count: 2, image: "/static/products/roast-coffee.png" },
];

function go(url) {
  uni.navigateTo({ url });
}
</script>

<style scoped>
.tab-offset {
  bottom: 74px;
}

.cart-scroll {
  height: calc(100vh - 240px);
}
</style>
