<template>
  <view class="screen">
    <s-status />
    <view class="detail-photo" style="height:320px">
      <image src="/static/products/city-sneaker.png" mode="aspectFill" />
    </view>
    <view class="detail-sheet" style="margin-top:0">
      <view class="detail-title">
        <view class="detail-row"><s-price value="299" /><text class="tag green">库存充足</text></view>
        <text class="detail-name">城市轻跑鞋 云感回弹轻量缓震</text>
      </view>
    </view>

    <view class="sku-mask" @tap="back"></view>
    <view class="sku-sheet">
      <view class="sku-head">
        <image src="/static/products/city-sneaker.png" mode="aspectFill" />
        <view>
          <s-price value="299" />
          <text class="sku-name">城市轻跑鞋 云感回弹轻量缓震</text>
          <text class="muted" style="font-size:12px">已选：米白 / 39码</text>
        </view>
        <button class="nav-action" @tap="back"><s-icon name="close" /></button>
      </view>

      <view class="sku-group">
        <text class="sku-label">颜色</text>
        <view class="swatches">
          <text class="swatch active" style="background:#f4efe8"></text>
          <text class="swatch" style="background:#263342"></text>
          <text class="swatch" style="background:#d8e6ff"></text>
        </view>
      </view>

      <view class="sku-group">
        <text class="sku-label">尺码</text>
        <view class="size-row">
          <text class="size-pill">36</text>
          <text class="size-pill">37</text>
          <text class="size-pill active">39</text>
          <text class="size-pill">40</text>
          <text class="size-pill">41</text>
        </view>
      </view>

      <view class="sku-group detail-row">
        <text class="sku-label" style="margin:0">数量</text>
        <view class="quantity"><button><s-icon name="minus" /></button><text>1</text><button><s-icon name="plus" /></button></view>
      </view>

      <button class="primary-btn" style="width:100%;margin-top:18px" @tap="go('/pages/cart/index')">加入购物车</button>
    </view>
  </view>
</template>

<script setup>
function back() {
  uni.navigateBack({ delta: 1 });
}

function go(url) {
  uni.navigateTo({ url });
}
</script>
