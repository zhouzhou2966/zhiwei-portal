<!-- 我的优化券 -->
<template>
  <div class="couponWrapper">
    <div class="personalCards">
      <!-- 页头：左标题、右入口。
           兑换优惠码已迁到领券中心（2026-12-02）—— 兑换是「获取券」的动作，和领取同类，
           入口归领券中心；这里只留持券管理相关的高频出口 -->
      <div class="couponHead">
        <h2 class="cpTitle">我的优惠券</h2>
        <div class="cpActs">
          <span class="cpGo" @click="() => $router.push('/main/coupon')">领券中心 ›</span>
          <span class="cpLink" @click="() => $router.push({path: '/account/main/myCouponExplain'})">使用说明</span>
        </div>
      </div>
      <div class="cpTabs">
        <TableSwitchBar :data="tableBar" @changeTable="changeTable"></TableSwitchBar>
      </div>
      <!-- 即将过期提示：券是过期作废的资产，「7 天内到期」是最该出现在列表上方的一句话。
           只挂在「未使用」页签 —— 另外两个页签的券已经不作数了，提示没有意义 -->
      <p class="cpWarn" v-if="actId === 1 && expiringSoon.length > 0">
        <span class="dot" aria-hidden="true"></span>
        {{ expiringSoon.length }} 张券将在 7 天内到期，建议先用：
        <em>{{ expiringSoonNames }}</em>
      </p>
      <!-- 请求失败：明确面板 + 重试。原来只弹一条 toast，列表停在空数组上，
           页面显示「暂无优惠券」，看起来像真的没有券 —— 其实是优惠券服务没起来。
           网关对「服务不存在」回的是 HTTP 200 + code:0，axios 不会 reject。 -->
      <div class="nodata" v-if="status === 'error'">
        <div class="errBox">
          <p class="errTitle">优惠券加载失败</p>
          <RetryButton @retry="getMyCouponData" />
        </div>
      </div>
      <div class="myCouponItems" v-else
           :class="{ 'is-empty': myCoupon.length === 0, 'is-one': myCoupon.length === 1, refreshing }">
        <!-- 用 <template v-if> 包起来，不要再用 v-else 直接配 list：
             中间只要多插一个 v-if 的元素（比如下面那条「已加载上限」提示），
             v-else 就会被它截走，结果是「有券」和「空状态」同时显示。 -->
        <template v-if="myCoupon.length > 0">
          <CouponCards :data="pagedCoupons" :type="actId"></CouponCards>
          <!-- 一次最多加载 FETCH_LIMIT 条（不分页请求，因为同款多张要在前端聚合）。
               超过时明确告知，否则用户会以为券就这么多 -->
          <p class="tipText couponTruncateTip" v-if="truncated > 0">
            券数量较多，当前只加载了 {{ FETCH_LIMIT }} 张，还有 {{ truncated }} 张未展示
          </p>
          <el-pagination
              v-if="myCoupon.length > pageSize"
              background
              layout="total, prev, pager, next"
              :total="myCoupon.length"
              :page-size="pageSize"
              :current-page="pageNo"
              class="couponPager"
              @current-change="p => pageNo = p"
          />
        </template>
        <div v-else class="nodata">
          <!-- 首屏还没回来时不要立刻显示「空」，否则会闪一下 -->
          <template v-if="status === 'loading'">
            <span class="tipText fadeInDelay">正在加载优惠券…</span>
          </template>
          <!-- 空状态不是死胡同：文案 + 主按钮 + 领券中心精选（可直接领）。
               只在「未使用」页签做推荐位 —— 另两个页签的空就是真的空 -->
          <template v-else>
            <Empty :desc="actId === 1 ? '还没有可用的优惠券' : '这里还空着'"></Empty>
            <p class="emptySub" v-if="actId === 1">去领券中心领一张，下单时能省一点是一点</p>
          </template>
        </div>
      </div>
    </div>
  </div>
</template>
<script setup>

/** 数据导入 **/
import {computed, onMounted, ref} from "vue";
import {ElMessage} from "element-plus";
// errMsg 取业务失败文案（禁止写 res.data.msg）；catchMsg 取网络层失败文案
import {errMsg, catchMsg} from "@/utils/request";
import RetryButton from "@/components/RetryButton.vue";
import {getMyCoupon, formatRule} from "@/api/class.js";
import {couponCopy, couponExpiringSoon} from "@/utils/couponEffect";
import {useRoute, useRouter} from "vue-router";
import {dataCacheStore} from "@/store"

// 组件导入
import TableSwitchBar from "./components/TableSwitch.vue";
import CouponCards from "@/components/CouponCards.vue";
import Empty from "@/components/Empty.vue";

const route = useRoute()
const router = useRouter()
const store = dataCacheStore()

/**
 * 页签上的数字 = 这一栏里有多少张卡（聚合后，不是 user_coupon 行数）。
 * 只给**当前**页签标数字：三个页签各拉一次接口只为标个数，请求数直接翻三倍，
 * 而用户点进去自然就看到了。数字的意义是「告诉你别的那栏有没有东西」，不是统计面板。
 */
const tableBar = ref([
  {id: 1, name: '未使用'},
  {id: 2, name: '已使用'},
  {id: 3, name: '已过期'},
])

// tab切换
const actId = ref(1)
const changeTable = id => {
  actId.value = id
  getMyCouponData(true)
}

// mounted生命周期
onMounted(async () => {
  getMyCouponData()
});

/** 方法定义 **/
// 我的优惠券数据获取
const myCoupon = ref([])
/**
 * loading / ok / error —— 三态必须显式区分。
 * 原来请求失败时 myCoupon 还是空数组，页面渲染成「暂无优惠券」，
 * 把「服务没起来」伪装成了「你没有券」。
 */
const status = ref('loading')
const errorMsg = ref('')
/**
 * 一次向接口要多少条。列表不做服务端分页，靠一个足够大的上限一次取完 ——
 * 因为「同款多张」要在前端聚合成 ×N，只取一页会算少。
 * 上限之外的条数用 truncated 明确告知，不能让用户以为就这些。
 */
const FETCH_LIMIT = 1000
// 超过 FETCH_LIMIT 没被拉回来的条数，>0 时列表底部给提示
const truncated = ref(0)

/**
 * 展示分页：在已聚合的卡片上切片，不发请求。
 * 为什么不交给后端分页：分页的单位必须是「卡片」而不是 user_coupon 行，
 * 否则同一张券的 3 张会被拆到两页，×N 角标就算错了。
 */
const pageSize = 6
const pageNo = ref(1)
const pagedCoupons = computed(() => {
  const start = (pageNo.value - 1) * pageSize
  return myCoupon.value.slice(start, start + pageSize)
})

/** 列表项统一加工：规则去重 + 券名去重，领券页和这里共用同一套 utils */
const normalizeCouponList = (list) => {
  list.forEach(d => {
    d.rule = formatRule(d)
    // 与领券页同一套去重，避免「我的优惠券」里券名和规则行重复
    const copy = couponCopy(d)
    d.displayTitle = copy.title
    d.displayRule = copy.rule
  })
  return list
}

/**
 * 静默拉一个 tab 的列表：不改 status / myCoupon。
 * 兑换成功后要轮询等 MQ 落库，如果每轮都走 getMyCouponData 会把 status 反复打回
 * loading，列表在浮层底下闪六次「正在加载优惠券…」。
 */
const fetchMyCouponList = async (statusId) => {
  const res = await getMyCoupon({ status: statusId, pageNo: 1, pageSize: FETCH_LIMIT })
  if (res && res.code == 200 && res.data) {
    const list = res.data.list || []
    return { ok: true, list: normalizeCouponList(list), total: Number(res.data.total) || list.length }
  }
  return { ok: false, res }
}

/**
 * 按券模板聚合成一张卡 + 数量角标。
 *
 * user_limit > 1 的券同一个人可以持有多张，后端就是多行记录。平铺渲染会出现几张
 * 一模一样的卡，用户反而看不出「这张券我有几张」。这里按模板 id 聚合，
 * 代表卡沿用第一条（列表按有效期升序，第一条就是最先过期的那张），并记 count。
 *
 * ⚠️ 只用于展示。兑换后找新券的差集必须用**未聚合**的原始行按 userCouponId 比 ——
 *    聚合会把新到的那张并进老卡里，userCouponId 还是老的那个，差集就永远为空。
 */
const aggregateCoupons = (list) => {
  const byTemplate = new Map()
  list.forEach(d => {
    if (d.count == null) d.count = 1
    const hit = byTemplate.get(d.id)
    if (hit) hit.count += 1
    else byTemplate.set(d.id, d)
  })
  return [...byTemplate.values()]
}

/** 统一落地一次列表结果：聚合展示 + 记录被截断的条数 */
const applyList = (r) => {
  myCoupon.value = aggregateCoupons(r.list)
  truncated.value = Math.max((r.total || 0) - r.list.length, 0)
  status.value = 'ok'
  // 数据换了（切 tab / 兑换后刷新）就回到第一页，
  // 否则可能停在一个已经不存在的页码上，看到一片空白
  pageNo.value = 1
  syncTabCount()
}

/** 把当前页签的数字对齐到刚拿到的列表长度（失败时列表为空，角标自然消失） */
const syncTabCount = () => {
  const hit = tableBar.value.find(t => t.id === actId.value)
  if (hit) hit.count = myCoupon.value.length
}

/** 7 天内到期的券：卡片自己会标暖色，顶部再汇总一句，扫一眼就知道该先用哪几张 */
const expiringSoon = computed(() => {
  if (actId.value !== 1) return []
  return myCoupon.value.filter(d => couponExpiringSoon(d))
})
const expiringSoonNames = computed(() => {
  const names = expiringSoon.value.map(d => d.displayTitle || d.name).filter(Boolean)
  return names.length > 3 ? `${names.slice(0, 3).join('、')} 等` : names.join('、')
})

// 切换页签时静默刷新：保留旧列表 + 变淡，不闪「正在加载优惠券…」
const refreshing = ref(false)

/**
 * @param {boolean} silent 切页签时传 true：不把 status 打回 loading
 */
const getMyCouponData = async (silent = false) => {
  if (silent) refreshing.value = true
  else status.value = 'loading'
  try {
    const r = await fetchMyCouponList(actId.value)
    if (r.ok) {
      applyList(r)
      return
    }
    myCoupon.value = []
    errorMsg.value = errMsg(r.res, '优惠券加载失败，请稍后重试')
    status.value = 'error'
    syncTabCount()
  } catch (err) {
    myCoupon.value = []
    errorMsg.value = catchMsg(err, '优惠券加载失败，请稍后重试') || '请先登录后查看优惠券'
    status.value = 'error'
    syncTabCount()
  } finally {
    refreshing.value = false
  }
}

</script>
<style lang="scss" src="./index.scss"></style>
