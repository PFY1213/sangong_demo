<template>
  <view class="screen">
    <s-status />
    <view class="nav">
      <button class="nav-action" @tap="back"><s-icon name="back" /></button>
      <view class="nav-title">设计规范</view>
      <view class="capsule"><view class="capsule-dot"></view><view class="capsule-line"></view><s-icon name="home" /></view>
    </view>

    <scroll-view scroll-y class="app-scroll no-tab design-system">
      <view class="section-head">
        <text class="section-title">品牌基调</text>
        <text class="tag">效率感</text>
      </view>
      <view class="panel" style="padding:12px;margin-top:10px">
        <text class="muted" style="font-size:13px;line-height:1.62">明亮、可信、适合日用好物与品质消费。橙色负责购买行动，蓝色负责服务信息，绿色负责安心权益。</text>
      </view>

      <view class="section">
        <view class="section-head"><text class="section-title">颜色</text><text class="section-link">Token</text></view>
        <view class="token-card">
          <view class="colors">
            <text class="color-dot" style="background:#ff6f2d"></text>
            <text class="color-dot" style="background:#10b981"></text>
            <text class="color-dot" style="background:#3f74e8"></text>
            <text class="color-dot" style="background:#232b37"></text>
          </view>
        </view>
      </view>

      <view class="section token-grid">
        <view class="token-card">
          <text class="token-title">标题</text>
          <text class="type-sample-title">品质好物</text>
          <text class="type-sample-desc">20 / 16 / 13px 分级</text>
        </view>
        <view class="token-card">
          <text class="token-title">按钮</text>
          <view class="component-row">
            <button class="primary-btn">立即购买</button>
            <button class="ghost-btn">收藏</button>
          </view>
        </view>
      </view>

      <view class="section">
        <view class="section-head"><text class="section-title">组件</text><text class="section-link">Reusable</text></view>
        <view class="token-card">
          <view class="component-row">
            <text class="chip active">综合</text>
            <text class="chip">销量</text>
            <view class="tag green"><s-icon name="shield" /><text>正品保障</text></view>
            <text class="tag blue">次日达</text>
          </view>
          <view style="height:10px"></view>
          <s-product-card image="/static/products/cream-serum.png" title="山茶花舒缓精华霜 50ml" price="129" sold="已售 2.4k" />
        </view>
      </view>

      <view class="section">
        <view class="section-head"><text class="section-title">页面导航</text><text class="section-link">15 screens</text></view>
        <view class="page-list">
          <s-page-link v-for="page in pages" :key="page.path" :title="page.title" :subtitle="page.subtitle" :icon="page.icon" :path="page.path" />
        </view>
      </view>
    </scroll-view>
  </view>
</template>

<script setup>
const pages = [
  { title: "首页", subtitle: "活动、快捷入口、推荐商品", icon: "home", path: "/pages/home/index" },
  { title: "分类", subtitle: "侧边类目和三级分类", icon: "grid", path: "/pages/category/index" },
  { title: "搜索结果", subtitle: "筛选标签和商品列表", icon: "search", path: "/pages/search/index" },
  { title: "商品详情", subtitle: "商品图、优惠、评价、购买栏", icon: "package", path: "/pages/detail/index" },
  { title: "SKU 弹窗", subtitle: "颜色、尺码、数量选择", icon: "plus", path: "/pages/sku/index" },
  { title: "购物车", subtitle: "店铺分组和结算", icon: "cart", path: "/pages/cart/index" },
  { title: "确认订单", subtitle: "地址、优惠、支付方式", icon: "wallet", path: "/pages/checkout/index" },
  { title: "支付成功", subtitle: "结果反馈和推荐商品", icon: "check", path: "/pages/payment-success/index" },
  { title: "我的", subtitle: "会员、资产、订单入口", icon: "user", path: "/pages/mine/index" },
  { title: "订单列表", subtitle: "多状态订单卡片", icon: "card", path: "/pages/orders/index" },
  { title: "物流详情", subtitle: "包裹时间线", icon: "truck", path: "/pages/logistics/index" },
  { title: "优惠券中心", subtitle: "券包领取和权益", icon: "ticket", path: "/pages/coupons/index" },
  { title: "店铺首页", subtitle: "店铺信息、关注、热销", icon: "store", path: "/pages/store/index" },
  { title: "售后申请", subtitle: "退款原因和凭证上传", icon: "message", path: "/pages/after-sales/index" },
];

function back() {
  uni.navigateBack({ delta: 1 });
}
</script>

<style scoped>
.page-list {
  display: grid;
  gap: 10px;
}
</style>
