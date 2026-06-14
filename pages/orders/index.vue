<template>
  <view class="screen">
    <s-status />
    <view class="nav">
      <button class="nav-action" @tap="back"><s-icon name="back" /></button>
      <view class="nav-title">我的订单</view>
      <view class="capsule"><view class="capsule-dot"></view><view class="capsule-line"></view><s-icon name="home" /></view>
    </view>

    <view class="order-tabs">
      <text class="active">全部</text>
      <text>待付款</text>
      <text>待发货</text>
      <text>待收货</text>
      <text>售后</text>
    </view>

    <scroll-view scroll-y class="app-scroll with-order-tabs">
      <view class="order-card" v-for="item in orders" :key="item.shop">
        <view class="order-card-head">
          <text class="order-shop">{{ item.shop }}</text>
          <text class="order-status" :style="{ color: item.statusColor || '#ff6f2d' }">{{ item.status }}</text>
        </view>
        <view class="order-mini">
          <image :src="item.image" mode="aspectFill" />
          <view><text class="order-mini-title">{{ item.title }}</text><text class="order-mini-desc">{{ item.desc }}</text></view>
        </view>
        <view class="order-card-foot">
          <text>{{ item.footer }}</text>
          <button class="small-btn" @tap="go(item.path)">{{ item.action }}</button>
        </view>
      </view>
    </scroll-view>
  </view>
</template>

<script setup>
const orders = [
  {
    shop: "拾光自营旗舰店",
    status: "待收货",
    image: "/static/products/cream-serum.png",
    title: "山茶花舒缓精华霜 50ml",
    desc: "共 3 件商品，实付 ¥257",
    footer: "预计明日送达",
    action: "查看物流",
    path: "/pages/logistics/index",
  },
  {
    shop: "城市运动馆",
    status: "交易完成",
    statusColor: "#10b981",
    image: "/static/products/city-sneaker.png",
    title: "城市轻跑鞋 云感回弹",
    desc: "共 1 件商品，实付 ¥299",
    footer: "订单完成",
    action: "再次购买",
    path: "/pages/detail/index",
  },
  {
    shop: "拾光家居馆",
    status: "待评价",
    image: "/static/products/paper-lamp.png",
    title: "纸艺台灯 暖光阅读",
    desc: "共 1 件商品，实付 ¥139",
    footer: "7 天前签收",
    action: "评价晒单",
    path: "/pages/after-sales/index",
  },
];

function back() {
  uni.navigateBack({ delta: 1 });
}

function go(url) {
  uni.navigateTo({ url });
}
</script>
