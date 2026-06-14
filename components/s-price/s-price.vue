<template>
  <text class="price"><text class="currency">¥</text>{{ value }}</text>
</template>

<script setup>
defineProps({
  value: {
    type: [String, Number],
    required: true,
  },
});
</script>
