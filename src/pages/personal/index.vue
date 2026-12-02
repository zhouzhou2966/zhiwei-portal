<!-- 个人中心容器（/account）
     这里**不放任何导航**：订单 / 优惠券 / 积分 / 个人设置 四个入口都在顶栏
     （Header 右侧三项 + 头像），页内再放一条 tab 就是把目录抄第二遍。
     原来那套左导航（LeftNav）同理，一并去掉。

     本组件只剩一个职责：给这四个页面提供公共容器和样式作用域。
     ⚠️ 根节点的 .personalWrapper 类不能改名 —— index.scss 里 .content
     （白底 + 30px 内边距）、.personalMain > * 等规则都嵌套在它下面，
     改名的话四个页面会变成贴边的白板。 -->
<template>
  <div class="personalWrapper container">
    <div class="acctShell">
      <div class="personalMain">
        <router-view class="fx-1"></router-view>
      </div>
    </div>
  </div>
</template>
<style lang="scss" src="./index.scss"></style>
<style lang="scss" scoped>
/* 只剩上下 24px 内边距。左右由 .container 给，内容区保持全宽 */
.acctShell {
  flex: 1;
  min-height: 0;
  display: flex;
  flex-direction: column;
  padding: 24px 0;
}
</style>
