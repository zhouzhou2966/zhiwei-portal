<!--  我的订单 - 课程卡片行
      只被 myOrder.vue 使用（一单可能有多门课，多行之间用虚线分隔）。
      尺寸按「订单卡里的一行」设计：封面 96×54（16:9），标题一行截断，
      价格降一档 —— 这一行的主角是课程名，不是单价。 -->
<template>
  <div class="orderCards">
    <img :src="data.coverUrl" alt="" @click="() => $router.push({path: '/details/index', query:{id: data.courseId}})">
    <div class="info">
      <p class="tit">{{data.name}}</p>
      <p class="price">{{data.price === 0 ?  '免费' : '¥' + (data.price / 100).toFixed(2)}}</p>
    </div>
  </div>
</template>
<script setup>

// 接收父组件传来的标题
defineProps({
  data:{
    type: Object,
    default: {}
  }
})  
</script>
<style lang="scss" scoped>
.orderCards{
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 14px 0;
  // 一单多课时，课程之间用虚线分隔。不用实线：卡片外框已经是实线，
  // 内部再来一条实线会和边界抢层级
  & + &{
    border-top: 1px dashed rgba(27, 75, 107, .08);
  }
  img{
    width: 96px;
    height: 54px;
    flex: none;
    border-radius: 8px;
    object-fit: cover;
    cursor: pointer;
    background: var(--color-background1);
  }
  .info{
    min-width: 0;
  }
  .tit{
    font-size: 15px;
    font-weight: 500;
    line-height: 22px;
    color: #19232B;
    overflow: hidden;
    white-space: nowrap;
    text-overflow: ellipsis;
  }
  .price{
    margin-top: 4px;
    font-size: 13px;
    color: #8A9299;
  }
}
</style>
