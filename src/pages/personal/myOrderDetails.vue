<!-- 个人中心-我的订单-详情 -->
<template>
  <div class="myOrderDetailsWrapper ">
    <!-- 请求失败：明确面板 + 重试。
         原来失败时 orderDetails 是 undefined，模板上一堆 `orderDetails && ...` 全部渲染成空，
         页面变成「订单号：空 / 订单总价：￥0 / 无优惠券」，看着像一条金额为 0 的真实订单。 -->
    <div class="content odCard" v-if="status === 'error'">
      <!-- 失败态也保留「← 订单详情」标题行，和成功态位置一致，不出现孤零零一个箭头。
           箭头和标题必须包在 .odTitleLeft 里：.odTitle 是 space-between 的 flex，
           两个直接子节点会被推到左右两端 -->
      <div class="odTitle">
        <div class="odTitleLeft">
          <BackArrow />
          <h2>订单详情</h2>
        </div>
      </div>
      <div class="nodata">
        <div class="errBox">
          <p class="errTitle">订单详情加载失败</p>
          <RetryButton @retry="getOrderDetailsData" />
        </div>
      </div>
    </div>
    <!-- 成功态：两张卡 —— 上面是「这单是什么、走到哪一步」，下面是「买了什么、花了多少」。
         注意必须是一个 v-else-if 包住两块 —— 原来写成 v-if / v-else / v-else 三个兄弟节点，
         第二个 v-else 没有相邻 v-if，Vue 把前一个 v-else 整块丢弃，标题行和订单进度就从来没渲染过。 -->
    <template v-else-if="status === 'ok'">
      <!-- 卡一：订单身份 + 进度 -->
      <section class="content odCard">
        <header class="odHead">
          <div class="odTitle">
            <div class="odTitleLeft">
              <BackArrow />
              <h2>订单详情</h2>
            </div>
            <!-- 状态贴在卡片最右侧，和订单列表的卡头一致；
                 跟标题挤在一起会看起来像标题的附属标签 -->
            <span class="odStatus" :class="statusClass">{{ statusText }}</span>
          </div>
          <!-- 单号 / 下单时间 / 支付时间：一行三组，都是辅助信息，统一降一档。
               支付时间接口没单独给字段，从进度节点里取「付款」那一步的时间 -->
          <div class="odMeta">
            <span>订单号 <b>{{ orderDetails.id }}</b></span>
            <span>下单时间 <b>{{ orderDetails.createTime || '—' }}</b></span>
            <span>支付时间 <b>{{ payTime || '—' }}</b></span>
          </div>
        </header>

        <!-- 进度条：有时间的节点算「已走过」，最后一个走到的节点加一圈光晕当当前位置。
             原来是一条实线横穿所有圆点、圆点还是空心白圈，看不出走到哪了 -->
        <div class="steps" v-if="nodes.length">
          <div
            class="step"
            v-for="(n, i) in nodes"
            :key="i"
            :class="{ done: !!n.time, current: i === lastDone }"
          >
            <div class="dot"></div>
            <p class="stepName">{{ n.name }}</p>
            <p class="stepTime">{{ n.time || '—' }}</p>
          </div>
        </div>
      </section>

      <!-- 卡二：课程 + 金额 -->
      <section class="content odCard">
        <h3 class="odSecTitle">课程信息</h3>
        <!-- 用自绘行替代 el-table：这里最多几行、还要带封面和退款操作，
             el-table 的表头底色和边框跟订单列表的卡片风格打架 -->
        <div class="courseList">
          <div class="courseRow" v-for="d in details" :key="d.id">
            <img
              :src="d.coverUrl"
              alt=""
              @click="() => $router.push({ path: '/details/index', query: { id: d.courseId } })"
            >
            <div class="crMain">
              <p class="crName">{{ d.name }}</p>
              <p class="crMeta">课程价格 ¥{{ amountConversion(d.price) }}</p>
            </div>
            <div class="crPay">实付<em>¥{{ amountConversion(d.realPayAmount) }}</em></div>
            <div class="crAct">
              <button v-if="d.canRefund" class="linkBtn" @click="openRefundDialog('refund', d)">申请退款</button>
              <button v-else-if="d.refundStatus && d.refundStatus !== 3" class="linkBtn" @click="openRefundDialog('details', d)">退款详情</button>
              <span v-else class="crNone">—</span>
            </div>
          </div>
        </div>

        <!-- 金额汇总：右对齐的小面板。
             实付是这单真正的结论，字号抬到 22 并给主色；上面三行只做陪衬 -->
        <div class="sumBox">
          <div class="sumRow">
            <span>订单总价</span><em>¥{{ amountConversion(orderDetails.totalAmount) }}</em>
          </div>
          <div class="sumRow">
            <span>优惠券</span>
            <em v-if="couponRules.length" class="sumCoupon">{{ couponRules.join('、') }}</em>
            <em v-else class="sumMuted">无</em>
          </div>
          <!-- 优惠金额：只有真的减了钱才带负号。
               没优惠时显示「¥0.00」而不是「-¥0」—— 负号表示「减掉」，
               减掉 0 元没有意义，看起来还像算错了 -->
          <div class="sumRow">
            <span>优惠金额</span>
            <em v-if="Number(orderDetails.discountAmount) > 0" class="sumDiscount">-¥{{ amountConversion(orderDetails.discountAmount) }}</em>
            <em v-else class="sumMuted">¥0.00</em>
          </div>
          <div class="sumRow isTotal">
            <span>实付金额</span><em>¥{{ amountConversion(orderDetails.realAmount) }}</em>
          </div>
        </div>
      </section>
    </template>
    <!-- 加载中：之前 loading 期间直接渲染空的「课程信息」表格，会闪一下空表 -->
    <div class="content odCard" v-else>
      <div class="nodata"><span class="tipText fadeInDelay">正在加载订单详情…</span></div>
    </div>
    <!-- 申请退款 - start -->
    <el-dialog
        v-model="refundDialog"
        title="申请退款"
        width="40%"
    >
      <div class="refundCont">
        <div class="fx"><span class="lab">退款原因：</span>
          <el-select v-model="refundReason" class="m-2" style="width:100%;" placeholder="请选择退款原因">
            <el-option
                v-for="item in refundsOptions"
                :key="item"
                :label="item"
                :value="item"
            />
          </el-select>
        </div>
        <div class="fx">
          <span class="lab">问题描述：</span>
          <el-input
              v-model="questionDesc"
              rows="4"
              maxlength="200"
              placeholder="请输入退款详细描述"
              show-word-limit
              type="textarea"
          />
        </div>
      </div>
      <template #footer>
        <span class="dialog-footer">
          <div class="bt bt-grey" @click="refundDialog = false">取消</div>
          <div class="bt" type="primary" @click="refundApplyReq">提交</div>
        </span>
      </template>
    </el-dialog>
    <!-- 申请退款 - end -->
    <!-- 退款详情 - start -->
    <el-dialog
        v-model="refundDetailsDialog"
        title="退款详情"
        width="60%"
    >
      <div class="refundDetailsCont">
        <div class="tab">
          <div class="ut"><p class="ft-wt-600">退款ID</p>
            <p class="ft-cl-des">{{ refundDetailsData.id }}</p></div>
          <div class="ut"><p class="ft-wt-600">支付方式</p>
            <p class="ft-cl-des">{{ refundDetailsData.payChannel || "--" }}</p></div>
          <div class="ut"><p class="ft-wt-600">退款流水号</p>
            <p class="ft-cl-des">{{ refundDetailsData.refundOrderNo }}</p></div>
          <div class="ut"><p class="ft-wt-600">退款方式</p>
            <p class="ft-cl-des">{{ refundDetailsData.refundChannel }}</p></div>
          <div class="ut"><p class="ft-wt-600">订单ID</p>
            <p class="ft-cl-des">{{ refundDetailsData.orderId }}</p></div>
          <div class="ut"><p class="ft-wt-600">申请原因</p>
            <p class="ft-cl-des">{{ refundDetailsData.refundReason }}</p></div>
          <div class="row">
            <div class="ft-wt-600">操作时间</div>
            <div class="ft-cl-des fx-wp">
              <span>下单时间：{{ refundDetailsData.orderTime }}</span><span>支付时间{{ refundDetailsData.paySuccessTime }}</span>
              <span>退款申请时间：{{ refundDetailsData.createTime }}</span><span>退款审批时间：{{ refundDetailsData.approveTime }}</span>
            </div>
          </div>
          <div class="row">
            <p class="ft-wt-600">处理结果：</p>
            <p class="ft-cl-des" v-if="refundDetailsData.remark != null">
              审批结果：{{ refundDetailsData.remark ? '同意' : '拒绝退款' }}</p>
            <p class="ft-cl-des">审批意见：{{ refundDetailsData.approvalOpinion || '暂无！' }}</p>
          </div>
        </div>
      </div>
    </el-dialog>
    <!-- 退款详情 - end -->
  </div>
</template>
<script setup>

/** 数据导入 **/
import {computed, onMounted, ref} from "vue";
import {ElMessage} from "element-plus";
// errMsg 取业务失败文案（禁止写 res.data.msg）；catchMsg 取网络层失败文案
import {errMsg, catchMsg} from "@/utils/request";
import RetryButton from "@/components/RetryButton.vue";
import {getOrderDetails, refundsApply, refundsDetails} from "@/api/order.js";
import {useRoute} from "vue-router";
import {dataCacheStore} from "@/store"
import {amountConversion} from "@/utils/tool.js"
import {ElMessageBox} from 'element-plus'

// 组件导入
import BackArrow from "./components/BackArrow.vue";
// CardsTitle 已不再使用：详情页的「课程信息」改成普通区块标题（.odSecTitle），
// 与订单卡片的层级更贴；保留注释说明来源，避免以后有人以为漏了组件
import router from "../../router";

const route = useRoute()
const store = dataCacheStore()
const refundOrderDetail = ref({});
// 打开退款详情弹窗
const refundDialog = ref(false)
const openRefundDialog = (val, detail) => {
  refundOrderDetail.value = detail || '';
  val === 'details' ? refundDetailsReq() : refundDialog.value = true
}

// mounted生命周期
onMounted(async () => {
  getOrderDetailsData()
});

// 申请退款
const refundsOptions = ['由于技术故障引发课程无法学习', '未使用优惠券', '个人原因（个人网络原因，计划有变，账号异常等）', '课程内容不感兴趣', '其他']
const questionDesc = ref('')
const refundReason = ref('')

const refundDetailsDialog = ref(false)
const refundApplyReq = () => {
  if (refundReason.value === '') {
    ElMessage({
      message: '请选择退款原因',
      type: "error",
    });
    return false
  }
  if (questionDesc.value === "") {
    ElMessage({
      message: '请输入退款问题描述',
      type: "error",
    });
    return false
  }
  const params = {
    orderDetailId: refundOrderDetail.value.id,
    questionDesc: questionDesc.value,
    refundReason: refundReason.value
  }
  // 上面验证通过后申请退款
  refundsApply(params)
      .then((res) => {
        if (res.code === 200) {
          refundDialog.value = false;
          ElMessage({
            message: "退款成功",
            type: 'success'
          });
          router.push('/account/main/myOrder')
        } else {
          ElMessage({
            message: errMsg(res, '申请退款失败'),
            type: 'error',
            grouping: true
          });
        }
      })
      .catch((err) => {
        // 原来这里写的是「订单列表请求失败！」—— 申请退款挂了个订单列表的文案
        ElMessage({
          message: catchMsg(err, '申请退款失败，请稍后重试') || '申请退款失败',
          type: 'error',
          grouping: true
        });
      });
}
// 退款详情
const refundDetailsData = ref()
const refundDetailsReq = () => {
  refundsDetails(refundOrderDetail.value.id)
      .then((res) => {
        if (res.code === 200) {
          refundDetailsData.value = res.data
          refundDetailsDialog.value = true
        } else {
          ElMessage({
            message: errMsg(res, '退款详情加载失败'),
            type: 'error',
            grouping: true
          });
        }
      })
      .catch((err) => {
        ElMessage({
          message: catchMsg(err, '退款详情加载失败，请稍后重试') || '退款详情加载失败',
          type: 'error',
          grouping: true
        });
      });
}

// 获取订单详情信息
const orderDetails = ref()

/** 视图派生：进度节点、课程明细、优惠券文案 */
const nodes = computed(() => orderDetails.value?.progressNodes || [])
const details = computed(() => orderDetails.value?.details || [])
// couponDesc 是 "/" 分隔的多张券，split 后可能留空串，过滤掉
const couponRules = computed(() => (orderDetails.value?.couponRule || []).filter(Boolean))
/**
 * 最后一个「有时间」的节点 = 当前进度。
 * 接口的 progressNodes 没有状态字段，只有 time：空串表示这一步还没走到。
 */
const lastDone = computed(() => {
  const arr = nodes.value
  for (let i = arr.length - 1; i >= 0; i--) if (arr[i].time) return i
  return -1
})
/**
 * 支付时间：OrderVO 上没有单独的 payTime 字段，只能从进度节点里取。
 * 后端 packageProgressNodes 里「付款」这一节点取的就是 order.payTime，
 * 所以这里按名字匹配「付款」（顺带兼容「支付」）并确认 time 不为空。
 * 待支付订单没有这个节点，返回空串，模板显示「—」。
 */
const payTime = computed(() => {
  const n = nodes.value.find(x => x.time && (x.name === '付款' || x.name.indexOf('支付') > -1))
  return n ? n.time : ''
})
// 状态文案与配色，和订单列表页保持同一套（那边是 statusClass 函数，这里是映射表）
const STATUS_TEXT = { 1: '待支付', 2: '已支付', 3: '已关闭', 4: '已完成', 5: '已报名', 6: '退款中' }
const STATUS_CLASS = { 1: 'is-pending', 2: 'is-paid', 3: 'is-closed', 4: 'is-done', 5: 'is-signed', 6: 'is-refund' }
const statusText = computed(() => STATUS_TEXT[orderDetails.value?.status] || '—')
const statusClass = computed(() => STATUS_CLASS[orderDetails.value?.status] || 'is-closed')
// loading / ok / error：失败时必须和「加载成功但字段为空」区分开
const status = ref('loading')
const errorMsg = ref('')
const getOrderDetailsData = async () => {
  status.value = 'loading'
  try {
    const res = await getOrderDetails(route.query.id)
    if (res && res.code === 200 && res.data) {
      res.data.couponRule = res.data.couponDesc ? res.data.couponDesc.split("/") : [];
      orderDetails.value = res.data
      status.value = 'ok'
      return
    }
    errorMsg.value = errMsg(res, '订单详情加载失败，请稍后重试')
    status.value = 'error'
  } catch (err) {
    errorMsg.value = catchMsg(err, '订单详情加载失败，请稍后重试') || '请先登录后查看订单'
    status.value = 'error'
  }
}

// 
</script>
<style lang="scss" src="./index.scss"></style>
<style>
.ruleBox {
  display: flex;
  flex-direction: column;
  width: 200px;
}

.ruleBox span {
  width: 200px;
  overflow: hidden;
  line-height: 20px;
  height: 20px;
  text-align: right;
}
.myOrderDetailsWrapper .info .pirc {
  width: 200px;
}
</style>
