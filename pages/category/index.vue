<template>
  <view class="screen">
    <s-status />
    <view class="nav">
      <view class="search-pill grow" @tap="go('/pages/search/index')">
        <s-icon name="search" />
        <text class="search-text">搜索商品、品牌、店铺</text>
      </view>
      <view class="capsule"><view class="capsule-dot"></view><view class="capsule-line"></view><s-icon name="home" /></view>
    </view>

    <scroll-view scroll-y class="app-scroll has-tab">
      <view class="category-layout">
        <view class="side-cats">
          <text v-for="item in cats" :key="item" class="side-cat" :class="{ active: item === '推荐' }">{{ item }}</text>
        </view>
        <view class="cat-main">
          <view class="cat-banner">
            <text class="cat-title">品质生活馆</text>
            <text class="cat-desc">热门品类集中看，按场景快速选购。</text>
            <image src="/static/products/hero-market.png" mode="aspectFill" />
          </view>
          <view class="section-head section">
            <text class="section-title">热门分类</text>
            <text class="section-link">全部</text>
          </view>
          <view class="cat-grid">
            <view v-for="item in tiles" :key="item.name" class="cat-tile" @tap="go('/pages/search/index')">
              <image :src="item.image" mode="aspectFill" />
              <text>{{ item.name }}</text>
            </view>
          </view>
        </view>
      </view>
    </scroll-view>

    <s-tabbar active="category" />
  </view>
</template>

<script setup>
const cats = ["推荐", "美妆", "运动", "咖啡", "家居", "数码", "生鲜", "服饰", "母婴", "旅行"];
const tiles = [
  { name: "护肤", image: "/static/products/cream-serum.png" },
  { name: "运动鞋", image: "/static/products/city-sneaker.png" },
  { name: "咖啡", image: "/static/products/roast-coffee.png" },
  { name: "箱包", image: "/static/products/commute-bag.png" },
  { name: "家居", image: "/static/products/paper-lamp.png" },
  { name: "耳机", image: "/static/products/studio-headset.png" },
  { name: "水果", image: "/static/products/fresh-oranges.png" },
  { name: "智能", image: "/static/products/smart-speaker.png" },
  { name: "礼盒", image: "/static/products/hero-market.png" },
];

function go(url) {
  uni.navigateTo({ url });
}
</script>
