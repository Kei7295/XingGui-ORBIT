<script setup>
import { computed, onBeforeUnmount, onMounted, reactive, ref } from 'vue'
import {
  Plug, Waypoints, Cpu, CircleCheck, CircleAlert, CircleSlash, Server,
  RefreshCw, Save, ScanLine, Terminal, ArrowRight, ShieldCheck, Activity
} from 'lucide-vue-next'
import PageHeader from '../components/PageHeader.vue'
import UiButton from '../components/UiButton.vue'
import { api, toast } from '../lib/store'
import { ms } from '../lib/format'

const modes = [
  {
    id: 'mock',
    name: '演示内核',
    tag: 'MOCK',
    desc: '内置种子数据，零外部依赖。用于体验控制台与 OneBot 接口。',
    icon: Cpu
  },
  {
    id: 'napcat',
    name: '上游桥接',
    tag: 'NAPCAT',
    desc: '以 OneBot 11 客户端身份接入你自行部署的真实协议端，收发真实消息。',
    icon: Waypoints
  },
  {
    id: 'ntqq',
    name: '自研原生层',
    tag: 'NTQQ',
    desc: '直接驱动 QQNT 自带 wrapper.node。当前仅完成原生接口探测。',
    icon: Plug
  }
]

const form = reactive({
  upstreamUrl: 'ws://127.0.0.1:3001',
  upstreamToken: '',
  qqPath: '',
  uin: '',
  signerUrl: ''
})

const status = ref(null)
const busy = ref('')
const probe = ref(null)
const signerProbe = ref(null)
let poll = null

const mode = computed(() => status.value?.mode || 'mock')
const activeMode = computed(() => modes.find((m) => m.id === mode.value) || modes[0])
const upstream = computed(() => status.value?.upstream || {})
const native = computed(() => status.value?.native || {})
const capabilities = computed(() => status.value?.capabilities || {})
const blockers = computed(() => status.value?.blockers || [])
const bridged = computed(() => upstream.value.status === 'online')

const upstreamTone = computed(
  () =>
    ({ online: 'badge-success', connecting: 'badge-warning', offline: 'badge-danger', error: 'badge-danger' })[
      upstream.value.status
    ] || 'badge'
)
const upstreamLabel = computed(
  () =>
    ({ online: '已连接', connecting: '连接中', offline: '已断开', idle: '未启用', closed: '已关闭' })[
      upstream.value.status
    ] || upstream.value.status || '未启用'
)

const capabilityRows = computed(() => [
  { key: 'login', label: '账号登录', hint: '会话建立与在线状态' },
  { key: 'receiveMessage', label: '接收消息', hint: '群聊 / 私聊事件上报' },
  { key: 'sendMessage', label: '发送消息', hint: '文本与富媒体下发' },
  { key: 'groupManage', label: '群管理', hint: '禁言、名片、踢人等动作' }
])

function fill(next) {
  status.value = next
  if (next?.upstream?.url && !form.upstreamUrl) form.upstreamUrl = next.upstream.url
  if (next?.native) form.qqPath = form.qqPath || next.native.root || ''
}

async function load() {
  try {
    fill(await api.get('/api/protocol'))
  } catch (err) {
    toast({ title: '读取协议状态失败', description: err.message, tone: 'danger' })
  }
}

async function switchMode(id) {
  if (id === mode.value || busy.value) return
  busy.value = `mode-${id}`
  try {
    fill(await api.post('/api/protocol', { mode: id }))
    toast({ title: `已切换到${modes.find((m) => m.id === id)?.name}`, tone: 'success' })
  } catch (err) {
    toast({ title: '切换失败', description: err.message, tone: 'danger' })
  } finally {
    busy.value = ''
  }
}

async function saveUpstream() {
  busy.value = 'upstream'
  try {
    fill(
      await api.post('/api/protocol', {
        mode: 'napcat',
        upstreamUrl: form.upstreamUrl,
        upstreamToken: form.upstreamToken
      })
    )
    toast({ title: '上游配置已应用', description: '正在尝试建立 WebSocket 连接', tone: 'success' })
  } catch (err) {
    toast({ title: '保存失败', description: err.message, tone: 'danger' })
  } finally {
    busy.value = ''
  }
}

async function saveNative() {
  busy.value = 'native'
  try {
    fill(
      await api.post('/api/protocol', {
        mode: 'ntqq',
        qqPath: form.qqPath,
        uin: form.uin,
        signerUrl: form.signerUrl
      })
    )
    toast({ title: '原生层配置已保存', tone: 'success' })
  } catch (err) {
    toast({ title: '保存失败', description: err.message, tone: 'danger' })
  } finally {
    busy.value = ''
  }
}

async function probeSigner() {
  busy.value = 'signer'
  signerProbe.value = null
  try {
    signerProbe.value = await api.post('/api/protocol/probe')
    await load()
  } catch (err) {
    toast({ title: '签名服务探测失败', description: err.message, tone: 'danger' })
  } finally {
    busy.value = ''
  }
}

async function probeNative() {
  busy.value = 'probe'
  probe.value = null
  try {
    probe.value = await api.post('/api/protocol/native/probe')
    await load()
    toast({
      title: probe.value.ok ? '原生层探测完成' : '原生层不可用',
      description: probe.value.ok ? `发现 ${probe.value.keys.length} 个接口` : probe.value.error,
      tone: probe.value.ok ? 'success' : 'warning'
    })
  } catch (err) {
    toast({ title: '探测失败', description: err.message, tone: 'danger' })
  } finally {
    busy.value = ''
  }
}

onMounted(async () => {
  await load()
  poll = setInterval(load, 4000)
})

onBeforeUnmount(() => clearInterval(poll))
</script>

<template>
  <div>
    <PageHeader
      eyebrow="BRIDGE / 协议接入"
      title="接入"
      description="决定 ORBIT 的账号与消息由谁提供。三种模式可随时切换，切换后能力矩阵实时生效。"
    >
      <template #actions>
        <span class="badge" :class="mode === 'mock' ? 'badge-info' : bridged ? 'badge-success' : 'badge-warning'">
          {{ activeMode.tag }} · {{ mode === 'mock' ? 'ACTIVE' : bridged ? 'LIVE' : 'PENDING' }}
        </span>
        <UiButton size="sm" :loading="busy === 'reload'" @click="load">
          <template #icon><RefreshCw :size="13" /></template>
          刷新状态
        </UiButton>
      </template>
    </PageHeader>

    <div class="grid gap-4 xl:grid-cols-[1fr_336px]">
      <div class="flex flex-col gap-4">
        <!-- mode picker -->
        <div class="card fade-up overflow-hidden">
          <div class="card-head">
            <div>
              <p class="micro mb-1.5">PROTOCOL MODE</p>
              <h2 class="card-title">协议模式</h2>
            </div>
            <Waypoints :size="15" class="text-muted-foreground" />
          </div>
          <div class="grid gap-3 p-5 sm:grid-cols-3">
            <button
              v-for="item in modes"
              :key="item.id"
              class="group relative flex flex-col items-start gap-2 rounded-lg border p-4 text-left transition-colors"
              :class="
                mode === item.id
                  ? 'border-[color:var(--fg)] bg-muted'
                  : 'border-border hover:border-border-strong hover:bg-muted/40'
              "
              :disabled="!!busy"
              @click="switchMode(item.id)"
            >
              <div class="flex w-full items-center justify-between">
                <component :is="item.icon" :size="16" />
                <span class="mono text-[9px] tracking-[0.12em] text-subtle-foreground">{{ item.tag }}</span>
              </div>
              <p class="text-[13px] font-medium">{{ item.name }}</p>
              <p class="text-[11px] leading-relaxed text-muted-foreground">{{ item.desc }}</p>
              <span
                v-if="mode === item.id"
                class="mt-1 flex items-center gap-1 text-[10px] font-medium"
              >
                <CircleCheck :size="11" /> 当前模式
              </span>
              <span
                v-else-if="busy === `mode-${item.id}`"
                class="mt-1 text-[10px] text-muted-foreground"
              >切换中…</span>
            </button>
          </div>
        </div>

        <!-- napcat config -->
        <div v-if="mode === 'napcat'" class="card fade-up overflow-hidden" style="--d: 60ms">
          <div class="card-head">
            <div>
              <p class="micro mb-1.5">UPSTREAM / ONEBOT 11 CLIENT</p>
              <h2 class="card-title">上游协议端</h2>
            </div>
            <span class="badge" :class="upstreamTone">{{ upstreamLabel }}</span>
          </div>
          <div class="grid gap-4 p-5 sm:grid-cols-2">
            <div class="field sm:col-span-2">
              <label class="field-label">上游地址</label>
              <input v-model="form.upstreamUrl" class="input input-mono" placeholder="ws://127.0.0.1:3001" />
              <p class="field-hint">支持 ws / wss / http / https，断线按 3s 间隔自动重连。</p>
            </div>
            <div class="field">
              <label class="field-label">Access Token</label>
              <input
                v-model="form.upstreamToken"
                type="password"
                class="input input-mono"
                placeholder="留空表示不带鉴权"
                autocomplete="new-password"
              />
              <p class="field-hint">以 Bearer 方式附加到握手请求。</p>
            </div>
            <div class="field">
              <label class="field-label">运行时</label>
              <div class="panel-inset grid grid-cols-2 gap-2 px-3 py-2 text-[11px]">
                <span class="text-muted-foreground">重连次数</span>
                <span class="mono text-right">{{ upstream.reconnects || 0 }}</span>
                <span class="text-muted-foreground">最近错误</span>
                <span class="mono truncate text-right" :title="upstream.lastError">
                  {{ upstream.lastError || '—' }}
                </span>
              </div>
            </div>
          </div>
          <div class="flex flex-wrap items-center justify-between gap-2 border-t border-border px-5 py-3">
            <p class="text-[11px] text-muted-foreground">
              事件会转发到 OneBot 客户端、反向 WS 与事件上报；动作请求按 echo 回包。
            </p>
            <UiButton size="sm" variant="primary" :loading="busy === 'upstream'" @click="saveUpstream">
              <template #icon><Save :size="12" /></template>
              应用并连接
            </UiButton>
          </div>
        </div>

        <!-- ntqq config -->
        <div v-if="mode === 'ntqq'" class="card fade-up overflow-hidden" style="--d: 60ms">
          <div class="card-head">
            <div>
              <p class="micro mb-1.5">NATIVE / WRAPPER.NODE</p>
              <h2 class="card-title">自研原生层</h2>
            </div>
            <span class="badge" :class="native.found ? 'badge-success' : 'badge-danger'">
              {{ native.found ? 'FOUND' : 'MISSING' }}
            </span>
          </div>
          <div class="grid gap-4 p-5 sm:grid-cols-2">
            <div class="field sm:col-span-2">
              <label class="field-label">QQNT 安装目录</label>
              <input
                v-model="form.qqPath"
                class="input input-mono"
                placeholder="C:\Program Files\Tencent\QQNT"
              />
              <p class="field-hint">
                留空则自动探测 Windows / macOS / Linux 的常见路径。当前：
                <span class="mono">{{ native.wrapperPath || '未找到 wrapper.node' }}</span>
              </p>
            </div>
            <div class="field">
              <label class="field-label">QQ 号</label>
              <input v-model="form.uin" class="input input-mono" placeholder="10001" />
            </div>
            <div class="field">
              <label class="field-label">签名服务地址</label>
              <input v-model="form.signerUrl" class="input input-mono" placeholder="http://127.0.0.1:8080" />
              <p class="field-hint">qsign 风格，本仓库不含签名算法。</p>
            </div>
          </div>
          <div class="flex flex-wrap items-center justify-between gap-2 border-t border-border px-5 py-3">
            <p class="text-[11px] text-muted-foreground">
              探测会在独立子进程 dlopen，只清点接口，不发起网络请求。
            </p>
            <div class="flex items-center gap-2">
              <UiButton size="sm" :loading="busy === 'probe'" @click="probeNative">
                <template #icon><ScanLine :size="12" /></template>
                探测原生层
              </UiButton>
              <UiButton size="sm" :loading="busy === 'signer'" @click="probeSigner">
                <template #icon><Activity :size="12" /></template>
                探测签名
              </UiButton>
              <UiButton size="sm" variant="primary" :loading="busy === 'native'" @click="saveNative">
                <template #icon><Save :size="12" /></template>
                保存
              </UiButton>
            </div>
          </div>
        </div>

        <!-- mock hint -->
        <div v-if="mode === 'mock'" class="card fade-up p-5" style="--d: 60ms">
          <div class="flex items-start gap-3">
            <Server :size="15" class="mt-0.5 text-muted-foreground" />
            <div>
              <p class="text-[12.5px] font-medium">演示内核正在运行</p>
              <p class="mt-1 text-[11px] leading-relaxed text-muted-foreground">
                账号、消息与群聊均为本地种子数据，不会连接腾讯服务器。需要真实消息时切换到「上游桥接」，
                并在上一步填入你自行部署的协议端地址。
              </p>
            </div>
          </div>
        </div>

        <!-- probe result -->
        <div v-if="probe || native.probe" class="card fade-up overflow-hidden" style="--d: 90ms">
          <div class="card-head">
            <div>
              <p class="micro mb-1.5">NATIVE SCAN</p>
              <h2 class="card-title">原生接口清单</h2>
            </div>
            <Terminal :size="15" class="text-muted-foreground" />
          </div>
          <div class="p-5">
            <div class="mb-3 flex flex-wrap items-center gap-2 text-[11px]">
              <span class="badge" :class="(probe || native.probe).ok ? 'badge-success' : 'badge-danger'">
                {{ (probe || native.probe).ok ? 'OK' : 'FAILED' }}
              </span>
              <span class="text-muted-foreground">耗时 {{ ms((probe || native.probe).elapsedMs || 0) }}</span>
              <span class="text-muted-foreground">接口 {{ ((probe || native.probe).keys || []).length }} 个</span>
              <span class="text-muted-foreground">服务 {{ ((probe || native.probe).services || []).length }} 个</span>
            </div>
            <p v-if="(probe || native.probe).error" class="mb-3 text-[11px] text-[color:var(--danger)]">
              {{ (probe || native.probe).error }}
            </p>
            <div v-if="((probe || native.probe).services || []).length" class="mb-3 flex flex-wrap gap-1.5">
              <span
                v-for="s in (probe || native.probe).services"
                :key="s.name"
                class="badge badge-info h-[20px]"
              >{{ s.name }}</span>
            </div>
            <div
              v-if="((probe || native.probe).keys || []).length"
              class="panel-inset scroll-thin max-h-[220px] overflow-auto p-3"
            >
              <p class="mono grid gap-1 text-[10.5px] leading-relaxed">
                <span v-for="k in (probe || native.probe).keys" :key="k">{{ k }}</span>
              </p>
            </div>
          </div>
        </div>
      </div>

      <!-- right rail -->
      <div class="flex flex-col gap-4">
        <div class="card fade-up overflow-hidden">
          <div class="card-head">
            <div>
              <p class="micro mb-1.5">CAPABILITIES</p>
              <h2 class="card-title">能力矩阵</h2>
            </div>
            <ShieldCheck :size="15" class="text-muted-foreground" />
          </div>
          <div class="divide-y divide-border">
            <div
              v-for="row in capabilityRows"
              :key="row.key"
              class="flex items-center justify-between gap-3 px-5 py-3"
            >
              <div>
                <p class="text-[12px] font-medium">{{ row.label }}</p>
                <p class="mt-0.5 text-[10.5px] text-muted-foreground">{{ row.hint }}</p>
              </div>
              <span
                class="flex items-center gap-1 text-[10.5px] font-medium"
                :class="capabilities[row.key] ? 'text-[color:var(--success)]' : 'text-subtle-foreground'"
              >
                <component :is="capabilities[row.key] ? CircleCheck : CircleSlash" :size="12" />
                {{ capabilities[row.key] ? 'READY' : 'OFF' }}
              </span>
            </div>
          </div>
        </div>

        <div class="card fade-up overflow-hidden" style="--d: 60ms">
          <div class="card-head">
            <div>
              <p class="micro mb-1.5">BLOCKERS</p>
              <h2 class="card-title">阻塞项</h2>
            </div>
            <span class="badge" :class="blockers.length ? 'badge-warning' : 'badge-success'">
              {{ blockers.length }}
            </span>
          </div>
          <div class="p-5">
            <div v-if="blockers.length" class="flex flex-col gap-2">
              <div
                v-for="(item, index) in blockers"
                :key="index"
                class="flex items-start gap-2 rounded-md border border-border bg-surface-2 px-3 py-2"
              >
                <CircleAlert :size="12" class="mt-0.5 shrink-0 text-[color:var(--warning)]" />
                <p class="text-[11px] leading-relaxed text-muted-foreground">{{ item }}</p>
              </div>
            </div>
            <p v-else class="flex items-center gap-2 text-[11.5px] text-muted-foreground">
              <CircleCheck :size="13" class="text-[color:var(--success)]" />
              当前模式没有阻塞项
            </p>
          </div>
        </div>

        <div class="card fade-up p-5" style="--d: 90ms">
          <p class="micro mb-2">NATIVE</p>
          <div class="flex flex-col gap-1.5 text-[11px]">
            <div class="flex items-center justify-between gap-2">
              <span class="text-muted-foreground">wrapper.node</span>
              <span class="mono truncate text-right" :title="native.wrapperPath">
                {{ native.wrapperPath ? 'FOUND' : 'MISSING' }}
              </span>
            </div>
            <div class="flex items-center justify-between gap-2">
              <span class="text-muted-foreground">版本</span>
              <span class="mono">{{ native.version || '—' }}</span>
            </div>
            <div class="flex items-center justify-between gap-2">
              <span class="text-muted-foreground">签名服务</span>
              <span class="mono" :class="status?.signer?.ok ? 'text-[color:var(--success)]' : ''">
                {{ status?.signer?.ok ? `${ms(status.signer.latencyMs)} · OK` : status?.signer?.configured ? '不可用' : '未配置' }}
              </span>
            </div>
          </div>
          <button
            class="mt-3 flex w-full items-center justify-between rounded-md border border-border px-3 py-2 text-[11px] text-muted-foreground transition-colors hover:border-border-strong hover:text-foreground"
            @click="probeNative"
          >
            运行原生层探测
            <ArrowRight :size="12" />
          </button>
        </div>
      </div>
    </div>
  </div>
</template>
