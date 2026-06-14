<template>
  <text class="s-icon" :class="[`s-icon-${name}`, { strong }]">{{ glyph }}</text>
</template>

<script setup>
import { computed } from "vue";

const props = defineProps({
  name: {
    type: String,
    default: "dot",
  },
  strong: {
    type: Boolean,
    default: false,
  },
});

const glyphs = {
  search: "⌕",
  pin: "⌖",
  bell: "铃",
  home: "⌂",
  grid: "▦",
  cart: "购",
  user: "人",
  fire: "热",
  ticket: "券",
  package: "包",
  store: "店",
  heart: "♡",
  back: "‹",
  filter: "筛",
  chevron: "›",
  star: "★",
  shield: "保",
  message: "聊",
  check: "✓",
  truck: "送",
  wallet: "付",
  camera: "相",
  clock: "时",
  card: "卡",
  plus: "+",
  minus: "-",
  close: "×",
  dot: "•",
};

const glyph = computed(() => glyphs[props.name] || glyphs.dot);
</script>

<style scoped>
.s-icon {
  width: 18px;
  height: 18px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-size: 15px;
  line-height: 18px;
  font-weight: 800;
}

.s-icon.strong {
  font-weight: 950;
}
</style>
