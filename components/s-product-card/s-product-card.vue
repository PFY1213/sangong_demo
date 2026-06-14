<template>
  <view class="product-card" @tap="openDetail">
    <image class="product-image" :src="image" mode="aspectFill" />
    <view class="body">
      <text class="product-title">{{ title }}</text>
      <view class="product-meta">
        <s-price :value="price" />
        <text class="sold">{{ sold }}</text>
      </view>
    </view>
  </view>
</template>

<script setup>
const props = defineProps({
  title: {
    type: String,
    required: true,
  },
  image: {
    type: String,
    required: true,
  },
  price: {
    type: [String, Number],
    required: true,
  },
  sold: {
    type: String,
    default: "",
  },
  detailUrl: {
    type: String,
    default: "/pages/detail/index",
  },
});

function openDetail() {
  uni.navigateTo({ url: props.detailUrl });
}
</script>
