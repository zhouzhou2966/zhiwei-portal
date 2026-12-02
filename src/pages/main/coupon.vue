<!-- 首页 - 选择优惠券 -->
<template>
  <div class="discountChoiceWrapper">
    <!-- 页头：单行「领券中心 + 我的优惠券 / 兑换优惠码」，左右各缩进 50px 与下方卡片区对齐 ——
         不对齐时标题悬在容器边缘、卡片却内缩 50px，整页看着发飘（yyt 2026-12-02 反馈）。
         兑换码是「获取券」的动作，和领取同类，入口归到这里（原来挂在「我的优惠券」页头） -->
    <div class="container pageHead">
      <h2>领券中心</h2>
      <div class="headActs">
        <span class="exLink" @click="() => dialogVisible = true">兑换优惠码</span>
        <span class="mineLink" @click="() => router.push('/account/main/myCoupon')">我的优惠券 ›</span>
      </div>
    </div>
    <div class="couponItems container bg-wt">
      <template v-if="couponData.length > 0">
        <div class="mainCouponCards fx" v-for="(item, index) in couponData" :key="index"
             :class="{ 'is-flying-out': flyingId === item.id }">
          <div class="price ft-cl-wt" v-if="item.discountType == 4 || item.discountType == 1 || item.discountType == 3">
            <div>￥ <em>{{item.discountValue / 100}}</em></div>
            <div class="desc" v-if="item.displayRule">{{ item.displayRule }}</div>
          </div>
          <div class="price ft-cl-wt" v-if="item.discountType == 2 || item.discountType == 5">
            <div><em>{{item.discountValue / 10}}</em> 折</div>
            <div class="desc" v-if="item.displayRule">{{ item.displayRule }}</div>
          </div>
          <div class="info">
            <div class="tit">{{ item.displayTitle || item.name }}</div>
            <div><em>适用分类：</em>{{ couponScopeText(item, categoryMap) }}</div>
            <div><em>有效日期：</em> {{item.termDays ? `${item.termDays}天` : parseDate(item.termEndTime).format('YYYY-MM-DD hh:mm:ss')}}</div>
          </div>
          <!-- 「还能不能再领」和「手里有没有可用的」是两件事，不能再用 received 一票否决：
               user_limit > 1 的券领过一张之后 received 就是 true，原来的写法会把按钮
               直接换成「去使用」，用户再也点不到「领取」，第二张永远领不了。 -->
          <div class="butCont fx-ct">
            <span
              v-if="item.available"
              @click="getCouponData(item, $event)"
              class="bt bt-primary"
              :class="{ 'bt-loading': receivingId === item.id, 'bt-fail': failId === item.id }"
            >{{ receivingId === item.id ? '领取中' : (item.remainCount > 1 ? `还可领 ${item.remainCount} 张` : '立即领取') }}</span>
            <span v-else-if="item.received" @click="() => $router.push('/search/index')" class="bt">去使用</span>
            <!-- 区分两种「不能领」：库存发完了，还是你自己的额度用完了。
                 后端没返回 soldOut（旧版本）时回退成原来的「已领完」，不显示误导性文案 -->
            <span v-else class="bt bt-grey">{{ item.soldOut === true ? '已领完' : (item.remainCount === 0 ? '已领过' : '已领完') }}</span>
            <!-- 还能领、但手里也有未使用的券：给「去使用」留个次要入口 -->
            <span v-if="item.available && item.received" class="useLink"
                  @click="() => $router.push('/search/index')">去使用</span>
          </div>
        </div>
      </template>
      <!-- 没有可领券时的空状态：等接口返回后再显示，避免首屏闪一下「暂无优惠券」 -->
      <div v-else-if="!loading" class="nodata">
        <Empty desc="暂无优惠券"></Empty>
      </div>
    </div>
    <!-- 领券成功后的翻卡浮层，替代原来的纯文字 toast -->
    <CouponFlipDialog
      v-model:visible="flipVisible"
      :coupons="flipCoupons"
      :origin-rect="flipOrigin"
      @closed="onFlipClosed"
      @use="onFlipUse"
      @mine="goMine"
    />

    <!-- 兑换码弹窗（自「我的优惠券」迁入，2026-12-02）：
         预检 + 兑换的交互原样保留，成功反馈复用上面的翻卡浮层 -->
    <el-dialog
        v-model="dialogVisible"
        title="兑换优惠券"
        width="440px"
        @closed="resetExchange"
    >
      <div class="exchangeCoupon fx"><span>优惠券码：</span>
        <el-input
            type="text"
            v-model="inputVal"
            maxlength="10"
            clearable
            placeholder="请输入 8~10 位兑换码"
            @input="onCodeInput"
        />
      </div>

      <!-- 预检结果：把「会换到什么券、能不能兑」提前摆出来。
           原来只有点了「兑换」才被一句「超出领取数量」挡住 —— 用户手里只有一串码，
           既不知道换的是什么券，也不知道自己的额度用在哪了，只会觉得「有效码凭什么不给我」。 -->
      <div class="exchangePreview" v-if="previewLoading || preview">
        <div class="pvLoading" v-if="previewLoading">正在查询兑换码…</div>
        <template v-else>
          <!-- 只有真的解析出券模板才画券面。码已被使用 / 无效时后端不会填券信息，
               这时画出来就是一张「优惠券 ¥0」的空卡，比不画更让人困惑。 -->
          <div class="pvCoupon" v-if="preview.couponId" :class="{ 'is-blocked': !preview.canExchange }">
            <div class="pvFace">
              <span class="sym" v-if="previewFace.symbol">{{ previewFace.symbol }}</span><em>{{ previewFace.amount }}</em><span class="unit" v-if="previewFace.unit">{{ previewFace.unit }}</span>
            </div>
            <div class="pvInfo">
              <p class="pvName">{{ previewCopy.title || '优惠券' }}</p>
              <p class="pvRule" v-if="previewCopy.rule">{{ previewCopy.rule }}</p>
              <p class="pvTerm" v-if="preview.termDays">领取后 {{ preview.termDays }} 天内有效</p>
            </div>
          </div>
          <p class="pvTip" :class="{ bad: !preview.canExchange }">
            <template v-if="preview.canExchange">可以兑换，兑完你将持有 {{ preview.userCount + 1 }} 张（每人限领 {{ preview.userLimit }} 张）</template>
            <template v-else>{{ preview.reason || '暂不可兑换' }}</template>
          </p>
        </template>
      </div>

      <template #footer>
        <span class="dialog-footer">
          <div class="bt bt-grey" @click="exchanging ? null : dialogVisible = false">取消</div>
          <div class="bt" :class="{ 'is-disabled': submitBlocked }"
               @click="submitBlocked ? null : exchangeCouponHandle()">{{ exchangeBtnText }}</div>
        </span>
      </template>
    </el-dialog>
  </div>
</template>
<script setup>
// errMsg：统一取后端错误提示（禁止写 res.data.msg —— 业务失败时响应体里没有 data 字段，见 utils/request.js）
// catchMsg：catch 分支专用（区分超时/断网/401，见 utils/request.js）
import { errMsg, catchMsg } from '@/utils/request'
/** 数据导入 **/

import { onBeforeUnmount, onMounted, ref, shallowRef, computed } from "vue";
import { useRouter } from 'vue-router';
import { ElMessage } from "element-plus";
import { parseDate } from '@/utils/date';
// getMyCoupon / exchangeCoupon / previewExchangeCoupon：兑换码链路（自「我的优惠券」迁入，2026-12-02）
import { getCollectableCoupon, getCoupon, getMyCoupon, exchangeCoupon, previewExchangeCoupon, formatRule } from "@/api/class.js";
import { isCouponRenderable, couponCopy, couponFace } from '@/utils/couponEffect';
import { couponScopeText, loadCategoryMap } from '@/utils/couponScope';
// 组件导入
import Empty from "@/components/Empty.vue";
import CouponFlipDialog from "@/components/CouponFlipDialog.vue";
const router = useRouter();
const couponData = ref([]);
// 三级分类 id -> 名称：券范围只拿到 id，名称本地映射（模块内缓存，切页面不重复请求）
const categoryMap = shallowRef(new Map());
// 首屏请求未返回前不显示空状态，否则会先闪一下「暂无优惠券」
const loading = ref(true);
// 翻卡浮层：flipCoupons 是「本次领到的券」，目前一次一张，组件按数组设计以便以后扩多张
const flipVisible = ref(false);
const flipCoupons = ref([]);
// 被点的那张列表卡的视口坐标，浮层据此播「卡片飞过来」。
// 存成纯对象而不是 DOMRect：DOMRect 带原型，跨组件传参时容易在响应式包装里出意外。
const flipOrigin = ref(null);
// 正在「飞出去」的那张卡。飞行副本的起点和它在屏幕上完全重合，
// 所以原卡必须在副本出现的同时让位，否则会看到「列表里还留着一张，空中又飞着一张」。
const flyingId = ref(null);
// 正在领取的券 id：按钮据此置灰，挡住连点（后端 Lua 会挡重复领，但前端不该把请求发出去）
const receivingId = ref(null);
// 领取失败的那张券 id：用来抖一下按钮。失败没有浮层（没抢到就没有券面可翻），
// 只靠 ElMessage 的话，注意力在按钮上的用户会以为「点了没反应」。
const failId = ref(null);
let failTimer = 0;
let refreshTimer = 0;
// 本次打开页面里已经领过的券 id。领券是 MQ 异步落库，刷新时后端可能还没算上这张券，
// 不记住的话按钮会在刷新后闪回「立即领取」（用户以为没领到，会再点一次）。
const justClaimed = new Set();

// mounted生命周期
onMounted(() => {
  // 获取可领优惠券（超值优惠券）
  getCollectableCouponData()
  // 分类树与券列表并行拉，谁先回来都不影响对方；失败时文案退化成「指定分类课程」
  loadCategoryMap().then((map) => {
    categoryMap.value = map
  })
});

/** 方法定义 **/
// 获取可领优惠券（超值优惠券）
const getCollectableCouponData = async () => {
  await getCollectableCoupon()
  .then((res) => {
      if (res.code == 200) {
        res.data.forEach(d => {
          d.rule = formatRule(d);
          // 券名里若已经复述了满减条件，展示时剥掉，规则行保留（见 couponCopy 注释）
          const copy = couponCopy(d);
          d.displayTitle = copy.title;
          d.displayRule = copy.rule;
          // 刚领过但 MQ 还没落库的券，强制按「已领」渲染，避免按钮状态回退
          if (justClaimed.has(d.id)) d.received = true;
        });
        couponData.value = res.data;
      } else {
        ElMessage({
          message:errMsg(res),
          type: 'error'
        });
      }
    })
    .catch(() => {
      ElMessage({
        message: "分类请求出错！",
        type: 'error'
      });
    })
    .finally(() => {
      loading.value = false;
    });
}

// 优惠券领取
// ⚠️ 后端 receive 是「Redis 扣库存 + 发 MQ」的异步链路，返回 void：
//    接口 200 只代表受理成功，此刻 user_coupon 表里还没有记录。
//    所以成功后既不能立刻重拉列表（received 由未使用记录数算出，必然是 false，按钮会闪回「立即领取」），
//    也不能马上去「我的优惠券」里找这张券——浮层展示的是列表这条数据。
const getCouponData = async (item, ev) => {
  if (receivingId.value) return;   // 并发保护：动画期间/请求未回时不再发第二次
  receivingId.value = item.id;
  // 记下这张卡此刻的位置，供浮层播「飞过来」。必须在点击瞬间取：
  // 领取成功后按钮会从「立即领取」变「去使用」，卡片内容跟着变，再取就不准了。
  const cardEl = ev?.currentTarget?.closest?.('.mainCouponCards');
  const r = cardEl?.getBoundingClientRect();
  flipOrigin.value = r ? { left: r.left, top: r.top, width: r.width, height: r.height } : null;
  try {
    const res = await getCoupon({ id: item.id });
    if (res.code !== 200) {
      ElMessage({ message: errMsg(res), type: 'error' });
      flashFail(item.id);
      return;
    }
    if (!isCouponRenderable(item)) {
      // 数据异常时不该弹一张空卡面，退回原来的文字提示
      ElMessage({ message: '优惠券领取成功!', type: 'success' });
      scheduleRefresh();
      return;
    }
    // 本地先置为已领：动画期间卡片要显示「去使用」，且列表不该出现「还能再领」的错觉
    item.received = true;
    // user_limit > 1 的券还能继续领，本地把额度递减掉，
    // 否则要等浮层关掉后的定时刷新才更新，用户会以为「领了这张就不能再领了」
    if (typeof item.remainCount === 'number' && item.remainCount > 0) {
      item.remainCount -= 1;
      item.available = item.remainCount > 0;
    }
    justClaimed.add(item.id);
    flipCoupons.value = [item];
    // 原卡让位给飞行副本（必须在 flipVisible 之前设，否则会先看到两张卡同框）
    flyingId.value = item.id;
    flipVisible.value = true;
  } catch (e) {
    ElMessage({ message: catchMsg(e, '领取失败，请稍后重试'), type: 'error' });
    flashFail(item.id);
  } finally {
    receivingId.value = null;
  }
}

/**
 * 失败的轻量反馈：按钮抖一下。
 * 为什么不弹浮层：浮层是「翻卡给人惊喜」的正反馈，失败时再弹一层会把失败包装成奖励，
 * 而且没领到券就没有可信的券面数据可展示。抖动 + 文字提示是成本最低也最准确的空间反馈。
 */
const flashFail = (id) => {
  // 先摘掉再挂，否则同一张券连续失败时 class 没变化，动画不会重播
  failId.value = null;
  window.requestAnimationFrame(() => {
    failId.value = id;
  });
  window.clearTimeout(failTimer);
  failTimer = window.setTimeout(() => {
    failId.value = null;
  }, 420);
}

/**
 * 领券后才刷新列表，且必须延迟。
 * 用户关掉浮层时 MQ 往往还没消费完，立即刷新会让「去使用」闪回「立即领取」，
 * 800ms 是留给消费落库的缓冲；仍没跟上也没关系，下次进页面会自然对齐。
 */
const scheduleRefresh = (delay = 800) => {
  window.clearTimeout(refreshTimer);
  refreshTimer = window.setTimeout(() => {
    getCollectableCouponData();
  }, delay);
}

const onFlipClosed = () => {
  // 浮层关了，让位的卡片要回来（此时后端可能还没落库，卡片显示的是本地置的「去使用」）
  flyingId.value = null;
  scheduleRefresh();
};

// 「去使用」跳搜索页而不是「我的优惠券」：后者要等 MQ 落库才能查到，刚领完进去会看到空列表
const onFlipUse = () => router.push('/search/index');

// 「查看我的优惠券」：同样是刚领完，所以页面顶部给一句到账延迟的预期
const goMine = () => {
  ElMessage({ message: '券到账可能有几秒延迟，刷新即可看到', type: 'info', duration: 3000 });
  router.push('/account/main/myCoupon');
};

/* ---------- 兑换码兑换（自「我的优惠券」迁入，2026-12-02） ---------- */
// 预检 + 兑换的交互逻辑原样保留；成功反馈复用本页的翻卡浮层（flipVisible/flipCoupons）。
// 这里没有「我的券」列表可刷新：轮询只用来「等券到账再翻卡」，
// 等不到就降级成「已受理」warning，不汇报一个查不到的成功。

const dialogVisible = ref(false);
const inputVal = ref('');
const exchanging = ref(false);

// 输入即查：用户手里只有一串码，不查就只能靠点了「兑换」再被拒绝。
// 只读接口，不占名额不动库存，可以放心防抖调用。
const preview = ref(null);
const previewLoading = ref(false);
const previewFace = computed(() => couponFace(preview.value || {}));
// 券名和规则去重，和卡片列表用同一套（运营常把「满299减80」也写进券名）
const previewCopy = computed(() => {
  const p = preview.value || {}
  return couponCopy({...p, rule: formatRule(p)})
});
// 预检明确说不能兑换时才禁用按钮；预检没查成（断网/接口异常）不阻断，交给后端给最终结论
const submitBlocked = computed(() => exchanging.value || (!!preview.value && !preview.value.canExchange));
const exchangeBtnText = computed(() => {
  if (exchanging.value) return '兑换中';
  if (preview.value && !preview.value.canExchange) return '无法兑换';
  return '兑换';
});

let previewTimer = 0;
let previewSeq = 0;
const onCodeInput = () => {
  // 输入变了，旧结论立刻作废，避免「改完码还显示上一张券」
  preview.value = null;
  previewLoading.value = false;
  if (previewTimer) window.clearTimeout(previewTimer);
  const code = String(inputVal.value || '').trim().toUpperCase();
  // 兑换码是 8~10 位，不足就没必要打接口
  if (code.length < 8) return;
  previewTimer = window.setTimeout(() => queryPreview(code), 450);
};

const queryPreview = async (code) => {
  const seq = ++previewSeq;
  previewLoading.value = true;
  try {
    const res = await previewExchangeCoupon(code);
    if (seq !== previewSeq) return;   // 慢请求回来得晚，不能覆盖新输入的结果
    // 只有拿到完整预检结果才采用。其余情况一律当「没查成」：
    // 网关对不存在的路由也回 HTTP 200 + {code:0,msg:"请求路径不存在"}，
    // 如果把它当成「不能兑换」，预检一挂按钮就被禁用，用户连试都试不了。
    // 预检只是提前告知，最终判定必须由兑换接口做。
    if (res && res.code === 200 && res.data && res.data.valid !== false) {
      preview.value = res.data;
    } else if (res && res.code === 400 && res.msg) {
      // 400 是后端**主动判定的业务结论**（如码格式不合法 →「无效兑换码」），
      // 属于可靠信号，必须告诉用户；静默吞掉的话，输错一个字符就是「输入完没任何反应」。
      // 只有 code:0（网关路由不存在）这类不可靠信号才静默。
      preview.value = { valid: false, canExchange: false, reason: res.msg };
    } else {
      preview.value = null;
    }
  } catch (e) {
    if (seq !== previewSeq) return;
    // 预检查不了不等于不能兑，清空即可，按钮保持可点
    preview.value = null;
  } finally {
    if (seq === previewSeq) previewLoading.value = false;
  }
};

const resetExchange = () => {
  inputVal.value = '';
  preview.value = null;
  previewLoading.value = false;
  if (previewTimer) window.clearTimeout(previewTimer);
};

const sleep = (ms) => new Promise((r) => setTimeout(r, ms));

/**
 * 拉一份「未使用」券的原始行，用于兑换前后的差集比对。
 * 归一化（规则/券名去重）和「我的优惠券」列表共用同一套 utils，
 * 翻卡浮层渲染的是这些字段，必须先加工好再给组件。
 */
const EX_FETCH_LIMIT = 1000;
const fetchMyUnusedCoupons = async () => {
  const res = await getMyCoupon({ status: 1, pageNo: 1, pageSize: EX_FETCH_LIMIT });
  if (res && res.code == 200 && res.data) {
    const list = res.data.list || [];
    list.forEach((d) => {
      d.rule = formatRule(d);
      const copy = couponCopy(d);
      d.displayTitle = copy.title;
      d.displayRule = copy.rule;
    });
    return { ok: true, list, total: Number(res.data.total) || list.length };
  }
  return { ok: false, res };
};

/**
 * 兑换成功后找出「新到的那张券」。
 *
 * 为什么要轮询：后端 exchangeCoupon 是 Redis Lua（扣码/校验/原子标记）+ MQ 异步落库，
 * 接口返回 200 只代表受理成功，此刻 user_coupon 表里还没有记录，也不返回 couponId。
 * 所以只能「兑换前记快照 → 兑换后比对差集」，而且要比对几次等 MQ 消费完。
 *
 * ⚠️ 差集必须用 userCouponId，不能用 id：
 *    id 是券模板 id，同一个兑换码对应的券被两个人兑换时 id 完全相同，差集会算空。
 */
const collectFreshCoupons = async (beforeIds) => {
  for (let i = 0; i < 7; i += 1) {
    const r = await fetchMyUnusedCoupons().catch(() => null);
    if (!r || !r.ok) break;
    const fresh = r.list.filter((d) => !beforeIds.has(d.userCouponId));
    if (fresh.length) return fresh;
    await sleep(350);
  }
  return [];
};

const exchangeCouponHandle = async () => {
  // 兑换码统一去空格转大写：用户从微信里复制过来常带空格或小写
  const code = String(inputVal.value || '').trim().toUpperCase();
  if (code === "") {
    ElMessage({ message: '请输入正确的优惠券码' });
    return false;
  }
  // 兑换按钮连点会发多个请求：Lua 有防重，但前端不该把注定失败的请求发出去
  if (exchanging.value) return false;
  exchanging.value = true;
  try {
    // 快照失败不阻断兑换，降级成纯文字提示
    let beforeIds = null;
    try {
      const snap = await fetchMyUnusedCoupons();
      if (snap.ok) beforeIds = new Set(snap.list.map((d) => d.userCouponId));
    } catch (e) { beforeIds = null; }

    const res = await exchangeCoupon({ code });
    if (res.code != 200) {
      ElMessage({
        message: errMsg(res, '优惠券兑换失败'),
        type: 'error',
        grouping: true
      });
      return false;
    }
    dialogVisible.value = false;
    inputVal.value = '';

    const fresh = beforeIds ? await collectFreshCoupons(beforeIds) : [];
    const renderable = fresh.filter(isCouponRenderable);
    if (renderable.length) {
      // 浮层本身就是「兑换成功」的反馈，不再叠一条 toast，否则两套反馈互相抢
      flipCoupons.value = renderable;
      flipVisible.value = true;
    } else {
      // 轮询 2.5s 仍没等到新券。这里**不能**再说「兑换成功」：
      // 接口 200 只代表受理成功，券有没有落库是另一回事（实测有过「Redis 扣了库存、
      // 兑换码也标记了，但消费端判重把消息丢掉」的静默丢券）。断然说成功会让用户
      // 去列表里找不到券，反而更困惑。说「已受理 + 去哪确认」才是准确的说法。
      ElMessage({
        message: '兑换请求已受理，券到账可能有延迟，请稍后在「我的优惠券」查看',
        type: 'warning',
        duration: 5000
      });
    }
  } catch (err) {
    ElMessage({
      message: catchMsg(err, '优惠券兑换失败，请稍后重试') || '优惠券兑换失败',
      type: 'error',
      grouping: true
    });
  } finally {
    exchanging.value = false;
  }
};

onBeforeUnmount(() => {
  window.clearTimeout(refreshTimer);
  window.clearTimeout(failTimer);
  window.clearTimeout(previewTimer);
});

</script>
<style lang="scss" src="./index.scss"> </style>

<style lang="scss"> 
.discountChoiceWrapper{
  /* 页脚去掉了，底部留出呼吸空间；顶部 36px 给标题一行独立的高度 */
  padding: 36px 0 48px;

  /* 页头：单行标题 + 右侧入口，底细线。
     左右 padding 50px 与 .couponItems 的内缩一致 —— 标题左缘对齐卡片左缘、
     「我的优惠券」右缘对齐卡片右缘，整页才有同一条视觉轴线 */
  .pageHead{
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0 50px 18px;
    border-bottom: 1px solid rgba(27, 75, 107, .08);
    h2{
      margin: 0;
      font-size: 22px;
      font-weight: 600;
      letter-spacing: -0.2px;
      color: #19232B;
    }
  }
  .mineLink{
    font-size: 14px;
    line-height: 20px;
    color: var(--color-font2);
    cursor: pointer;
    transition: color .15s ease;
    &:hover{
      color: var(--color-main);
    }
  }
  .headActs{
    display: flex;
    align-items: center;
    gap: 22px;
  }
  /* 兑换码入口：文字链和「我的优惠券」并排（领取在卡上，兑换是低频动作不做成胶囊） */
  .exLink{
    font-size: 14px;
    line-height: 20px;
    color: var(--color-font2);
    cursor: pointer;
    transition: color .15s ease;
    &:hover{
      color: var(--color-main);
    }
  }
  .couponItems{
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    padding: 36px 50px 30px 50px;
  }
  /* 空状态：与「我的优惠券」页保持同一套写法（Empty 组件 + nodata 容器） */
  .nodata{
    width: 100%;
    height: calc(100vh - 450px);
    min-height: 320px;
    text-align: center;
    line-height: 100px;
    color: var(--color-font2);
  }
  .mainCouponCards{
    width: calc(50% - 20px);
    background: #FFFFFF;
    border: 1px solid rgba(27, 75, 107, .08);
    border-left:none;
    border-radius: 12px;
    box-shadow: 0 2px 10px rgba(27, 75, 107, .05);
    transition: transform .18s ease, box-shadow .18s ease;
    margin-bottom: 30px;
    margin-right: 40px;
    &:nth-child(2n){
      margin-right: 0;
    }
    /* 悬停轻抬：让「每张券是一张可以点的卡」有可感知的反馈 */
    &:hover{
      transform: translateY(-3px);
      box-shadow: 0 10px 24px rgba(27, 75, 107, .10);
    }
    /* 正在「飞出去」的那张：浮层的飞行副本起点和它完全重合，
       这里必须在同一帧让位，读起来才是「同一张卡变深色、然后飞向屏幕中央」。
       用 visibility 而不是 opacity —— 要的是瞬时替换，不是淡出；
       淡出会有一小段「两张卡都半透明」的重影。 */
    &.is-flying-out{
      visibility: hidden;
    }
    .price{
      width: 167px;
      height: 150px;
      /* 在红色券面 SVG 上叠一层光效渐变：左上提亮、右下压暗，
         价签从「一块平涂的红色」变成有一点体积感 */
      background:
        linear-gradient(160deg, rgba(255, 255, 255, .16) 0%, rgba(255, 255, 255, 0) 45%, rgba(0, 0, 0, .08) 100%),
        url('@/assets/bg_yhq1.svg') center center no-repeat;
      background-size: cover;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      font-weight: 400;
      font-size: 14px;
      em{
        font-style: normal;
        font-family: PingFangSC-Semibold;
        font-weight: 600;
        font-size: 42px;
      }
      .desc{
        padding: 0 15px;
        font-size: 12px;
        text-align: center;
      }
    }
    .info{
      display: flex;
      padding-left: 30px;
      text-align: left;
      flex-direction: column;
      justify-content: center;
      font-size: 14px;
      flex: 1;
      min-width: 0;
      line-height: 28px;
      .tit{
        font-weight: 500;
        font-size: 20px;  
        margin-bottom: 15px;
        /* 券名可能很长（「新人尝鲜券 无门槛10元」）：允许两行后省略。
           不设上限时，一旦所在列变窄就会退化成「一字一行」把卡片撑到 280px 高 */
        display: -webkit-box;
        -webkit-line-clamp: 2;
        -webkit-box-orient: vertical;
        overflow: hidden;
      }
      em{
        font-style: normal;
        color: var(--color-font3);
      }
    }
    .butCont{
      padding: 20px;
      /* 只作用于按钮本身。原来写的是 `.butCont span`，
         结果新加的「去使用」文字链（也是 span）被按 104px 宽的按钮渲染，
         两个元素吃掉 208px，把 .info 挤到只剩 84px —— 券名一字一行 */
      span.bt{
        display: inline-block;
        width: 104px;
        text-align: center;
        height: 40px;
        border-radius: 20px;
        font-size: 14px;
        transition: transform .15s ease, box-shadow .15s ease, background-color .15s ease;
      }
      /* 可领的券：红色渐变，呼应左侧券面 —— 「领」是这页唯一的主动作，
         用券面同色系把它从一排按钮里顶出来（.bt-primary 在模板里挂在 available 的按钮上） */
      span.bt-primary{
        background: linear-gradient(135deg, #F2705B 0%, #E0473C 100%);
        box-shadow: 0 6px 14px rgba(224, 71, 60, .26);
        &:hover{
          background: linear-gradient(135deg, #EE6450 0%, #D63E33 100%);
          transform: translateY(-1px);
          box-shadow: 0 8px 18px rgba(224, 71, 60, .32);
        }
        &:active{
          transform: translateY(0);
          box-shadow: 0 4px 10px rgba(224, 71, 60, .24);
        }
      }
      /* 去使用（已领过 / 次要操作）：白底描边，降一档，不和「领取」抢注意力。
         覆盖全局 .bt 的实心深蓝底 */
      span.bt:not(.bt-primary):not(.bt-grey){
        background: #FFFFFF;
        color: var(--color-main);
        box-shadow: inset 0 0 0 1px rgba(27, 75, 107, .28);
        &:hover{
          background: rgba(27, 75, 107, .05);
          color: var(--color-main);
        }
        &:active{
          background: rgba(27, 75, 107, .10);
          color: var(--color-main);
        }
      }
      /* 还能领、但手里也有未使用券时的次要入口 */
      .useLink{
        display: inline-block;
        margin-left: 10px;
        font-size: 12px;
        line-height: 40px;
        color: var(--color-font3);
        white-space: nowrap;
        vertical-align: top;
        cursor: pointer;
        &:hover{
          color: var(--color-main);
        }
      }
      /* 领取中：请求未回时置灰并断掉点击，避免连点发出第二个请求 */
      span.bt-loading{
        opacity: 0.6;
        pointer-events: none;
        cursor: default;
      }
      /* 领取失败：横向抖一下（1 次 420ms，与 flashFail 里的清除时长对齐） */
      span.bt-fail{
        animation: coupon-bt-shake 420ms cubic-bezier(.36,.07,.19,.97) both;
      }
    }
  }
}

/* 窄容器（1080 档）：两列时每张卡只有 ~423px —— 价签 167 + 按钮 144 之后券名只剩 80px，
   长名字会「一字一行」把卡撑到 280px 高。降到单列（885px 一张），信息全部一行放得下。
   1440 档仍是两列，不受影响。 */
@media (max-width: 1140px){
  .discountChoiceWrapper .couponItems .mainCouponCards{
    width: 100%;
    margin-right: 0;
  }
}

@keyframes coupon-bt-shake{
  0%, 100% { transform: translateX(0); }
  15%      { transform: translateX(-6px); }
  30%      { transform: translateX(6px); }
  45%      { transform: translateX(-4px); }
  60%      { transform: translateX(4px); }
  80%      { transform: translateX(-2px); }
}

/* 关了动效的用户：抖动会变成「抽一下」，改用静态描边标记，反馈还在但不位移 */
@media (prefers-reduced-motion: reduce){
  .discountChoiceWrapper .couponItems .mainCouponCards .butCont span.bt-fail{
    animation: none;
    box-shadow: 0 0 0 2px rgba(206, 76, 76, 0.55);
  }
}

/* ---------- 兑换码弹窗（自 personal/index.scss 迁入，2026-12-02） ----------
   el-dialog 默认 teleport 到 body，样式必须是全局规则才能命中。
   「我的优惠券」不再有兑换弹窗，那边的样式段已同步移除 */
.exchangeCoupon{
    display: flex;
    align-items: center;
    gap: 8px;
    span{
        white-space: nowrap;
        font-size: 14px;
    }
}
.exchangePreview{
    margin-top: 18px;
    .pvLoading{
        font-size: 13px;
        color: var(--color-font3);
    }
    .pvCoupon{
        display: flex;
        align-items: center;
        gap: 16px;
        padding: 14px 16px;
        border-radius: 8px;
        background: #FFF9F0;
        border: 1px solid #F3E3C8;
        &.is-blocked{
            background: #FAFAFA;
            border-color: #EAEAEA;
            .pvFace{ color: #9A9A9A; }
        }
    }
    .pvFace{
        min-width: 88px;
        text-align: center;
        color: #C0392B;
        font-weight: 600;
        font-style: normal;
        .sym{ font-size: 14px; }
        em{
            font-style: normal;
            font-size: 30px;
            line-height: 1;
        }
        .unit{ font-size: 13px; }
    }
    .pvInfo{
        flex: 1;
        min-width: 0;
        .pvName{
            font-size: 15px;
            font-weight: 500;
            margin-bottom: 6px;
        }
        .pvRule{
            font-size: 13px;
            color: var(--color-font3);
            margin-bottom: 4px;
        }
        .pvTerm{
            font-size: 12px;
            color: var(--color-font3);
        }
    }
    .pvTip{
        margin-top: 10px;
        font-size: 13px;
        line-height: 1.6;
        color: #B07C22;
        &.bad{ color: #C0392B; }
    }
}
/* 弹窗底部按钮：personal/index.scss 里有一份同规则的 .dialog-footer（mySet 等弹窗在用），
   那份挂在 /account 外壳下，领券中心页加载不到，这里给兑换弹窗自己带一份 */
.dialog-footer{
    display: flex;
    justify-content: flex-end;
    .bt{
        width: 80px;
        height: 36px;
        line-height: 36px;
        font-size: 14px;
        margin-left: 20px;
        border-radius: 4px;
    }
    // 预检判定不能兑换时的禁用态
    .bt.is-disabled{
        opacity: .5;
        cursor: not-allowed;
    }
}
</style>