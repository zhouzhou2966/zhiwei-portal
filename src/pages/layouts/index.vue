<!-- 架构页面 -->
<template>
<div class="layoutsWrapper fx-fd-col" :class="{'personalBg': isPersonal, 'accountBg': isAccount}">
  <Header></Header>
    <router-view class="fx-1"/>
  <!-- 学习中心不挂页脚：整页锁一屏后，页脚会常驻底部吃掉近 180px 高度，
       内容区只剩 600px 出头，卡片被切在半截上。
       页脚只留在「门户浏览页」（首页 / 领券中心 / 搜索 / 课程详情 / 问答详情），
       「应用 / 流程页」（个人中心 /account、交易 /pay、群聊、学习播放页）不挂 ——
       这些页面用户是来办事的，页脚的备案与合作机构信息帮不上忙，
       内容少的时候（比如优惠券只有两张）反而把白卡顶出一屏，看着像页面没排完。
       个人中心（/account）借用学习中心的侧栏壳，走普通文档流，同样不挂 -->
  <Footer v-if="!hideFooter"></Footer>
  </div>
</template>
<script setup>
import { computed } from 'vue';
import { useRoute } from 'vue-router';
import Footer from '@/components/Footer.vue';
import Header from '@/components/Header.vue';

const route = useRoute();
/**
 * 学习中心专属的雾蓝背景带。
 *
 * 为什么不直接改 body：全站每一页都会跟着变（首页、搜索、详情都是米色系）。
 * 挂在外壳上按路由加类，只影响 /personal/**。
 * 为什么不用冷白底方案：那要把 --color-background1 一起改冷，
 * 而卡片、输入框、分隔线的底色全在用它，等于全站换肤。
 */
const isPersonal = computed(() => route.path.startsWith('/personal'));

/**
 * 个人中心 /account 的通栏浅灰底。
 * 为什么挂在外壳而不是 .personalWrapper：容器是 min(1280px, ...) 的定宽列，
 * 灰底挂在它上面，1440 宽的屏两侧会各留 80px 白边，像白纸上挖了一块灰。
 * 挂到 layoutsWrapper 上才是真正的通栏。
 * isPersonal 仍单独保留：雾蓝背景（.personalBg）只跟学习中心走，两者不能混用一个变量。
 */
const isAccount = computed(() => route.path.startsWith('/account'));

/**
 * 不挂页脚的路由前缀（应用 / 流程型页面）。
 * /search 是「探索」搜索页、/main/coupon 是领券中心 —— 都是功能页而非浏览页，
 * 页脚的备案与合作机构信息在这两页帮不上忙（yyt 2026-12-02 定）。
 */
const APP_PREFIXES = ['/personal', '/account', '/pay', '/learning', '/main/chat', '/search', '/main/coupon'];
const hideFooter = computed(() => APP_PREFIXES.some((p) => route.path.startsWith(p)));
</script>
<style lang="scss" scoped>
.layoutsWrapper {
  min-height: 100vh;
}
// 学习中心：整页锁定一屏，文档不滚。
// 滚动交给内容区自己（见 pages/personal/index.scss 的 .personalMain），
// 这样左侧导航是真正固定不动的，不会出现「滚到底侧栏跟着走、顶部留一条空白」。
// 页脚留在原位（不隐藏），只是不再随文档滚动。
.layoutsWrapper.personalBg {
  height: 100vh;
  overflow: hidden;
  background-color: #F5F4F0;
  background-image:
    linear-gradient(180deg, rgba(74, 127, 165, .22) 0, rgba(74, 127, 165, .09) 210px, rgba(74, 127, 165, 0) 440px),
    linear-gradient(180deg, #FCFBF7 0%, #EFEDE6 100%);
  background-repeat: no-repeat;
}
// 个人中心：通栏浅灰底。白卡（优惠券/积分/考试这类 personalCards）
// 和灰底的页面（订单/订单详情）都在这层灰上浮着，顶栏的发丝线把两者分开
.layoutsWrapper.accountBg {
  background-color: #F6F7F9;
}
</style>
