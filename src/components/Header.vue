<!-- 页面头部 · v40 壳层
     视觉对照 prototype/redesign.html 的 header：白底毛玻璃 + 下划线导航 + 胶囊搜索。
     业务逻辑全部保留：登录态探测、搜索直达 /search、购物车登录校验、
     订单 / 优惠券 / 积分直达入口、头像直达个人设置。 -->
<template>
  <header class="zwHeader">
    <div class="wrap hd">
      <router-link to="/" class="logo">知微<em>ZHIWEI</em></router-link>

      <nav>
        <span
          v-for="item in navItems"
          :key="item.key"
          :class="{ on: item.active }"
          @click="goNav(item)"
        >{{ item.label }}</span>
      </nav>

      <div class="search">
        <input
          v-model="input"
          type="text"
          placeholder="搜索课程、知识卡、话题"
          @keyup.enter="SearchHandle"
        />
        <i class="sIcon" @click="SearchHandle"></i>
      </div>

      <div class="acts">
        <!-- 原来这里有个「消息」入口，和主导航的「交流」指向同一个 /main/chat，
             重复了，去掉；未登录提示改由「交流」自己的 needLogin 负责 -->
        <span class="actLink" @click="goCart">购物车</span>
        <!-- 订单 / 优惠券 / 积分：交易与资产，从个人中心里提出来常驻顶栏。
             原来要「点头像 → 落在个人设置 → 在左导航里找一项」，四步才看到一张券；
             现在任意页面一次点击直达，页内再用顶部横 tab 互切（见 pages/personal/index.vue）。
             未登录的处理与购物车一致：先登录，回跳原页面 -->
        <span class="actLink" @click="goAct('/account/main/myOrder')">订单</span>
        <!-- 优惠券落在领券中心而不是我的优惠券：顶栏是获券动线，「领」是第一动作；
             兑换码入口也在领券中心。持券管理（我的优惠券）从领券中心页头的
             「我的优惠券 ›」进，不丢入口 -->
        <span class="actLink" @click="goAct('/main/coupon')">优惠券</span>
        <span class="actLink" @click="goAct('/account/main/myIntegral')">积分</span>

        <!-- 头像 = 个人设置入口：点击直达，不再弹下拉菜单。
             设置属于账户语义，留在头像上；退出登录在「个人设置」的账号安全页 -->
        <div
          v-if="userInfo && userInfo.name"
          class="userTrigger"
          title="个人设置"
          @click="goAccount"
        >
          <img class="avatar" :src="headerIcon" @error="onerrorImg" alt="" />
        </div>
        <div class="auth" v-else>
          <span @click="() => $router.push({ path: '/login', query: { md: 'register' } })">注册</span>
          <i>/</i>
          <span @click="() => $router.push('/login')">登录</span>
        </div>
      </div>
    </div>
  </header>
</template>
<script setup>
import { computed, onBeforeMount, ref, watch, watchEffect } from 'vue'
import { useRoute } from 'vue-router'
import { ElMessage } from 'element-plus'
import { useUserStore, isLogin, getToken, dataCacheStore } from '@/store'
import { getUserInfo } from '@/api/user'
import router from '../router'

// 默认头像（用户无头像或图片加载失败时使用）
const defaultImage = '/avatar-default.svg'

const store = useUserStore()
// 用户信息必须用 computed 直接绑 store（存快照会导致头像上传后不刷新，见旧版注释）
const userInfo = computed(() => store.getUserInfo)

const brokenIcon = ref('')
const headerIcon = computed(() => brokenIcon.value || userInfo.value.icon || defaultImage)
watch(() => userInfo.value.icon, () => { brokenIcon.value = '' })
const onerrorImg = () => { brokenIcon.value = defaultImage }

const input = ref('')
const route = useRoute()
const userStore = getToken()
const dataCache = dataCacheStore()

// 导航：学习 = 学习中心「我的课程」（游客点学习先去登录，与旧版学习中心入口行为一致）。
// 订单 / 优惠券 / 积分在右侧 acts 区（与消息、购物车同组），不占主导航位 ——
// 主导航是「去哪儿逛」，右侧是「我的东西」，两种心智不混在一行
const navItems = computed(() => [
  { key: 'home', label: '发现', path: '/main/index', active: route.path === '/main/index' },
  { key: 'explore', label: '探索', path: '/search/index', active: route.path.startsWith('/search') },
  {
    key: 'learn',
    label: '学习',
    path: '/personal/main/overview',
    // 个人中心（/account）不算「在学习」，顶栏学习不再高亮
    active: route.path.startsWith('/personal') || route.path.startsWith('/learning'),
    needLogin: true
  },
  // 「交流」要求登录：原来这条路径由 acts 区的「消息」入口带登录提示，
  // 两个入口合并成一个之后，needLogin 挪到这里，提示行为不变
  { key: 'chat', label: '交流', path: '/main/chat', active: route.path.startsWith('/main/chat'), needLogin: true }
])

const goNav = (item) => {
  if (item.needLogin && !(userInfo.value && userInfo.value.id)) {
    ElMessage({ message: '请先登录哦', type: 'warning' })
    router.push({ path: '/login', query: { redirect: item.path } })
    return
  }
  router.push(item.path)
}

onBeforeMount(async () => {
  // store 未登录时是 {}（truthy），判断有没有 id
  if (!userInfo.value.id) {
    if (await isLogin()) {
      const res = await getUserInfo()
      if (res.code === 200 && !!res.data) {
        store.setUserInfo(res.data)
      }
    } else {
      userStore.logout()
    }
  }
  if (Object.keys(route.query).length > 0) {
    input.value = route.query.key
  }
})

// 离开搜索页清空输入框；回到搜索页回填关键词
watchEffect(() => {
  if (route.path !== '/search/index') {
    input.value = ''
  } else {
    input.value = dataCache.getSearchKey
  }
})

// 头像点击直达个人设置。
// 订单 / 优惠券 / 积分已提到右侧 acts 区常驻，不再需要经过头像绕进个人中心；
// 头像只保留「账户」这一层语义（设置 / 账号安全 / 退出登录）
const goAccount = () => router.push('/account/main/mySet')

/**
 * 需要登录的入口统一走这里：已登录直接跳，未登录先登录并带 redirect 回跳。
 * 订单 / 优惠券 / 积分 / 购物车都要求鉴权，放游客进去只会 401 循环弹窗
 * （购物车旧版踩过，见下面 goCart 的注释）。
 */
const goAct = (path) => {
  if (userInfo.value && userInfo.value.id) {
    router.push(path)
  } else {
    ElMessage({ message: '请先登录哦', type: 'warning' })
    router.push({ path: '/login', query: { redirect: path } })
  }
}

/**
 * 购物车入口：未登录直接去登录页。
 * /ts/carts 需要鉴权，放游客进去只会 401 循环弹窗（旧版踩过，见旧版注释）。
 */
const goCart = () => goAct('/pay/carts')

// 搜索事件：写入缓存关键词并跳 /search（探索页的搜索态由 query.key 触发）
const SearchHandle = () => {
  if (input.value == '') {
    ElMessage({ type: 'error', message: '请输入搜索关键词！' })
    return false
  }
  dataCache.setSearchKey(input.value)
  router.push({ path: '/search', query: { key: input.value } })
}
</script>
<style lang="scss" scoped>
.zwHeader {
  position: sticky;
  top: 0;
  z-index: 20;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid var(--line);
  box-shadow: 0 1px 2px rgba(26, 29, 33, 0.03);
}

.wrap {
  width: min(1280px, calc(100% - 80px));
  margin: 0 auto;
}

.hd {
  height: 72px;
  display: flex;
  align-items: center;
  gap: 36px;
  // 一条发丝线把顶栏和内容分开：个人中心去掉页脚后整页都是白的，
  // 顶栏贴在内容上像同一张纸。线用极淡的冷灰，深色 hero 页上也不突兀
  border-bottom: 1px solid rgba(27, 75, 107, .08);
}

.logo {
  display: flex;
  align-items: baseline;
  gap: 7px;
  flex: none;
  font-size: 22px;
  font-weight: 600;
  letter-spacing: 2px;
  color: var(--main);

  em {
    font-family: var(--font-serif);
    font-size: 10.5px;
    font-style: normal;
    letter-spacing: 1.2px;
    color: var(--ink3);
  }
}

nav {
  display: flex;
  gap: 30px;
  /* 主导航不参与压缩：窗口变窄时优先缩搜索框，导航项不折行 */
  flex: none;

  span {
    font-size: 15px;
    color: var(--ink2);
    cursor: pointer;
    padding: 6px 0;
    position: relative;

    &:hover {
      color: var(--ink);
    }

    &.on {
      color: var(--ink);
      font-weight: 500;

      &::after {
        content: '';
        position: absolute;
        left: 0;
        right: 0;
        bottom: -2px;
        height: 2px;
        background: var(--main);
        border-radius: 2px;
      }
    }
  }
}

.search {
  margin-left: auto;
  display: flex;
  align-items: center;
  gap: 10px;
  /* 右侧多了「订单 / 优惠券 / 积分」三项之后，固定 280px 在 1024 屏会溢出
     （实测总宽约 986px，而 .wrap 在 1024 屏只有 944px）⇒ 允许收缩，
     最小 160px 保证搜索框还能正常输入。1280 及以上仍是 280px，观感不变 */
  flex: 0 1 280px;
  min-width: 160px;
  height: 38px;
  padding: 0 12px 0 14px;
  border: 1px solid var(--line);
  border-radius: 999px;
  background: var(--paper);
  transition: border-color 0.18s, background-color 0.18s;

  &:focus-within {
    border-color: var(--main-light2, #c8d8e2);
    background: #fff;
  }

  input {
    flex: 1;
    min-width: 0;
    border: 0;
    outline: 0;
    background: transparent;
    font-size: 13px;
    color: var(--ink);

    &::placeholder {
      color: var(--ink3);
    }
  }

  .sIcon {
    flex: none;
    width: 14px;
    height: 14px;
    cursor: pointer;
    border: 1.6px solid var(--ink3);
    border-radius: 50%;
    position: relative;

    &::after {
      content: '';
      position: absolute;
      right: -5px;
      bottom: -1px;
      width: 7px;
      height: 1.6px;
      background: var(--ink3);
      border-radius: 1px;
      transform: rotate(45deg);
    }
  }
}

.acts {
  display: flex;
  align-items: center;
  gap: 20px;
  color: var(--ink2);
  font-size: 13px;
  /* 入口变多之后不能被搜索框挤到换行：固定宽度，压缩全部让给 .search */
  flex: none;
  white-space: nowrap;

  .actLink {
    cursor: pointer;
    transition: color 0.15s;

    &:hover {
      color: var(--main);
    }
  }
}

.userTrigger {
  cursor: pointer;
  outline: none;

  .avatar {
    width: 32px;
    height: 32px;
    border-radius: 50%;
    object-fit: cover;
    border: 1px solid var(--line);
  }
}

.auth {
  display: flex;
  align-items: center;
  gap: 6px;

  span {
    cursor: pointer;

    &:hover {
      color: var(--main);
    }
  }

  i {
    color: var(--ink3);
    font-style: normal;
  }
}
</style>
