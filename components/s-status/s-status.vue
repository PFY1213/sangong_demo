<template>
  <view class="status" :class="{ dark }">
    <text>9:41</text>
    <view class="status-icons">
      <view class="signal"><text></text><text></text><text></text><text></text></view>
      <text>5G</text>
      <view class="battery"></view>
    </view>
  </view>
</template>

<script setup>
defineProps({
  dark: {
    type: Boolean,
    default: false,
  },
});
</script>
