<template>
  <view class="screen">
    <s-status />
    <view class="nav">
      <button class="nav-action" @tap="back"><s-icon name="back" /></button>
      <view class="nav-title">确认订单</view>
      <view class="capsule"><view class="capsule-dot"></view><view class="capsule-line"></view><s-icon name="home" /></view>
    </view>

    <scroll-view scroll-y class="app-scroll with-cta">
      <view class="address-panel">
        <view class="address-title"><s-icon name="pin" />林知夏  138****6621</view>
        <text class="address-text">浙江省杭州市西湖区文三路 88 号 6 幢 1202 室</text>
      </view>

      <view class="section panel">
        <view class="shop-row"><view class="inline-title"><s-icon name="store" /><text>拾光自营旗舰店</text></view><text class="tag green">次日达</text></view>
        <view class="order-product" v-for="item in products" :key="item.title">
          <image :src="item.image" mode="aspectFill" />
          <view>
            <text class="order-product-title">{{ item.title }}</text>
            <text class="order-product-desc">{{ item.spec }}</text>
            <view class="detail-row"><s-price :value="item.price" /><text class="muted" style="font-size:12px">x{{ item.count }}</text></view>
          </view>
        </view>
      </view>

      <view class="section panel summary-list">
        <view class="summary-row"><text>配送方式</text><text class="summary-value">快递免邮</text></view>
        <view class="summary-row"><text>优惠券</text><text class="summary-value" style="color:#ee4758">-¥30</text></view>
        <view class="summary-row"><text>会员权益</text><text class="summary-value" style="color:#ee4758">-¥20</text></view>
        <view class="summary-row"><text>支付方式</text><text class="summary-value">微信支付</text></view>
        <view class="summary-row"><text>订单备注</text><text>选填</text></view>
      </view>
    </scroll-view>

    <view class="bottom-checkout">
      <view class="checkout-copy">
        <text class="checkout-title">共 3 件</text>
        <view class="checkout-subtitle inline-title">实付 <s-price value="257" /></view>
      </view>
      <button class="primary-btn" @tap="go('/pages/payment-success/index')">提交订单</button>
    </view>
  </view>
</template>

<script setup>
const products = [
  { title: "山茶花舒缓精华霜 50ml", spec: "清爽型 · 数量 1", price: "129", count: 1, image: "/static/products/cream-serum.png" },
  { title: "中深烘咖啡豆 250g", spec: "坚果风味 · 数量 2", price: "79", count: 2, image: "/static/products/roast-coffee.png" },
];

function back() {
  uni.navigateBack({ delta: 1 });
}

function go(url) {
  uni.navigateTo({ url });
}
</script>
