<template>
  <view class="page-link" @tap="go">
    <view class="page-link-icon"><s-icon :name="icon" /></view>
    <view>
      <text class="page-link-title">{{ title }}</text>
      <text class="page-link-subtitle">{{ subtitle }}</text>
    </view>
    <s-icon name="chevron" />
  </view>
</template>

<script setup>
const props = defineProps({
  title: {
    type: String,
    required: true,
  },
  subtitle: {
    type: String,
    default: "",
  },
  icon: {
    type: String,
    default: "dot",
  },
  path: {
    type: String,
    required: true,
  },
});

function go() {
  uni.navigateTo({ url: props.path });
}
</script>
