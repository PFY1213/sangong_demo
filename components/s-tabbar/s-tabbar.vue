<template>
  <view class="tabbar">
    <view
      v-for="item in tabs"
      :key="item.key"
      class="tab"
      :class="{ active: item.key === active }"
      @tap="go(item.path)"
    >
      <view class="tab-icon-wrap">
        <s-icon :name="item.icon" />
        <text v-if="item.badge" class="badge">{{ item.badge }}</text>
      </view>
      <text>{{ item.label }}</text>
    </view>
  </view>
</template>

<script setup>
defineProps({
  active: {
    type: String,
    default: "home",
  },
});

const tabs = [
  { key: "home", label: "首页", icon: "home", path: "/pages/home/index" },
  { key: "category", label: "分类", icon: "grid", path: "/pages/category/index" },
  { key: "cart", label: "购物车", icon: "cart", path: "/pages/cart/index", badge: "4" },
  { key: "mine", label: "我的", icon: "user", path: "/pages/mine/index" },
];

function go(path) {
  uni.navigateTo({ url: path });
}
</script>
