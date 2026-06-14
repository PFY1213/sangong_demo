<template>
  <view class="screen">
    <s-status />
    <view class="nav">
      <button class="nav-action" @tap="back"><s-icon name="back" /></button>
      <view class="search-pill grow">
        <s-icon name="search" />
        <text class="search-text">护肤补水</text>
      </view>
      <button class="nav-action"><s-icon name="filter" /></button>
    </view>

    <scroll-view scroll-y class="app-scroll no-tab">
      <view class="chips">
        <text class="chip active">综合</text>
        <text class="chip">销量</text>
        <text class="chip">价格</text>
        <text class="chip">有券</text>
        <text class="chip">次日达</text>
      </view>

      <view class="section result-list">
        <view v-for="item in results" :key="item.title" class="result-item" @tap="go(item.url || '/pages/detail/index')">
          <image :src="item.image" mode="aspectFill" />
          <view>
            <text class="result-title">{{ item.title }}</text>
            <text class="result-desc">{{ item.desc }}</text>
            <view class="chips">
              <text v-for="tag in item.tags" :key="tag.text" class="tag" :class="tag.type">{{ tag.text }}</text>
            </view>
            <view class="product-meta" style="margin-top:8px">
              <s-price :value="item.price" />
              <text class="sold">{{ item.sold }}</text>
            </view>
          </view>
        </view>
      </view>
    </scroll-view>
  </view>
</template>

<script setup>
const results = [
  {
    title: "山茶花舒缓精华霜 50ml 补水修护",
    desc: "保湿修护，适合换季敏感肌。店铺会员再减 20。",
    image: "/static/products/cream-serum.png",
    price: "129",
    sold: "2.4k 人付款",
    tags: [{ text: "满199减30" }, { text: "次日达", type: "green" }],
    url: "/pages/detail/index",
  },
  {
    title: "智能香薰加湿器 卧室办公两用",
    desc: "细雾补水，低噪运行，三档定时。",
    image: "/static/products/smart-speaker.png",
    price: "189",
    sold: "870 人付款",
    tags: [{ text: "新品", type: "blue" }, { text: "7天无忧", type: "green" }],
  },
  {
    title: "阳光鲜橙礼盒 5斤装 产地直发",
    desc: "甜度精选，坏果包赔，48 小时发货。",
    image: "/static/products/fresh-oranges.png",
    price: "49",
    sold: "6.8k 人付款",
    tags: [{ text: "第二件8折" }, { text: "生鲜保障", type: "green" }],
  },
  {
    title: "Studio 轻量降噪耳机 长续航",
    desc: "通勤、学习、办公多场景，佩戴舒适。",
    image: "/static/products/studio-headset.png",
    price: "239",
    sold: "1.1k 人付款",
    tags: [{ text: "官方补贴", type: "blue" }, { text: "热卖" }],
  },
];

function back() {
  uni.navigateBack({ delta: 1 });
}

function go(url) {
  uni.navigateTo({ url });
}
</script>
