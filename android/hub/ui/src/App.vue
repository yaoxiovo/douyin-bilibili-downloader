<script setup>
import { computed, onMounted, reactive, ref } from 'vue'
import { Button, Tabs, Input, Select, Alert, Dialog, Image as FxImage, Empty, Skeleton } from 'fuxsto-design-pro'
import { request } from './bridge.js'

const tabs = [{label:'首页',value:'home'}, {label:'工作台',value:'work'}, {label:'消息',value:'messages'}, {label:'我的',value:'account'}]
const privatePages = ['projects','project','analytics','blog','dns','records','edge','zone','edgeRecords']
const titles = { projects:'项目详情', project:'项目详情', blog:'博客运营', status:'站点监控', analytics:'数据概览',
  dns:'DNS 解析', records:'DNS 记录', edge:'EdgeOne', zone:'EdgeOne 站点', edgeRecords:'EdgeOne 托管 DNS' }
const sites = [
  ['个人主页','https://yaoxi.wiki'], ['个人博客','https://blog.yaoxi.wiki'],
  ['壁纸站','https://pic.yaoxi.wiki'], ['网站状态页','https://status.yaoxi.wiki'],
]
const cloud = [['DNS 解析','腾讯云 DNSPod','dns'], ['EdgeOne','站点、解析与缓存','edge']]
const consoleUrls = { dns:'https://console.cloud.tencent.com/cns', edge:'https://console.cloud.tencent.com/edgeone' }
const account = reactive({ origin:'', account:'', pending:false })
const signedIn = computed(() => Boolean(account.account))
const current = ref({ name:'home' })
const name = computed(() => current.value.name)
const selected = computed(() => ['home','status','analytics'].includes(name.value) ? 'home'
  : ['messages','account'].includes(name.value) ? name.value : 'work')
const trail = []
const view = ref({})
const error = ref('')
const toast = ref('')
const loading = ref(false)
const query = ref('')
const bingSite = ref('yaoxi.wiki')
const period = ref('7d')
const zoneTab = ref('acceleration')
const dialog = ref(null)
const form = ref({})
const saving = ref(false)
let revision = 0
let polling = false

const service = (operation, data = {}) => request('api', { operation, data })
const feed = resource => request('public', { resource })
const errorText = issue => issue?.message || '暂时无法读取'
const statusOf = item => ({ available:'访问正常', slow:'响应较慢', unavailable:'访问异常' })[item?.status] || '暂无数据'
const statusPill = status => ({ available:'pill-ok', slow:'pill-warning', unavailable:'pill-locked' })[status] || 'pill-muted'
const sourceStatus = item => ({ 'not-configured':'服务端尚未配置数据源', 'no-data':'当前没有报表' })[item?.status] || '暂时无法读取'
const host = url => { try { return new URL(url).host } catch { return url || '' } }
const localized = value => typeof value === 'number' ? new Intl.NumberFormat('zh-CN').format(value) : '—'
const date = value => {
  if (!value) return '—'
  const result = new Date(value)
  return Number.isFinite(result.getTime()) ? result.toISOString().slice(0, 10) : '—'
}
const dateRange = item => `${date(item?.startAt)} 至 ${date(item?.endAt)}`
const projectChecks = check => [check.name, check.http ? 'HTTP ' + check.http : check.error,
  check.latency == null ? '' : check.latency + ' ms', check.expiresAt ? '证书到期 ' + date(check.expiresAt) : ''].filter(Boolean).join(' · ')
const runState = run => ({ success:'通过', failure:'失败', queued:'排队中', in_progress:'构建中', cancelled:'已取消', completed:'已结束' })[run?.conclusion || run?.status] || '未知'
const runPill = run => {
  const state = run?.conclusion || run?.status
  if (state === 'success') return 'pill-ok'
  if (state === 'failure') return 'pill-locked'
  if (state === 'queued' || state === 'in_progress') return 'pill-active'
  return 'pill-muted'
}
const recordPill = status => String(status).toLowerCase() === 'disable' ? 'pill-warning' : 'pill-ok'
const statusSummary = computed(() => {
  const items = view.value.status?.items || []
  const checks = items.flatMap(item => item.checks || [])
  return {
    projects: items.length,
    total: checks.length,
    healthy: checks.filter(check => check.status === 'available').length,
  }
})
const umami = computed(() => view.value.analytics?.umami)
const bing = computed(() => view.value.analytics?.bing)
const bingOptions = computed(() => (bing.value?.sites || []).map(item => ({ label:item.name, value:item.name })))
const selectedBing = computed(() => bing.value?.sites?.find(item => item.name === bingSite.value))
const bingStats = computed(() => selectedBing.value?.periods?.[period.value])
const visibleRepos = computed(() => (view.value.repositories || []).filter(item => item.name.toLowerCase().includes(query.value.trim().toLowerCase())))

function open(url) {
  request('open', { url }).catch(issue => { toast.value = errorText(issue) })
}

function enter(route, item = null, primary = false) {
  if (current.value.name === route && !item) return
  if (primary) trail.splice(0, trail.length)
  else trail.push(current.value)
  current.value = { name:route, item }
  if (name.value === 'zone') zoneTab.value = 'acceleration'
  window.scrollTo(0, 0)
  load()
}

function back() {
  if (dialog.value && !saving.value) { dialog.value = null; return true }
  if (saving.value) return true
  if (name.value === 'home' && !trail.length) return false
  current.value = trail.pop() || { name:'home' }
  window.scrollTo(0, 0)
  load()
  return true
}

window.HubNavBack = back

async function info() {
  Object.assign(account, await request('info'))
  if (account.pending) poll(1)
}

async function load() {
  const ticket = ++revision
  view.value = {}
  error.value = ''
  loading.value = true
  const active = current.value
  const add = async (key, response) => {
    try {
      const result = await response
      if (ticket === revision) view.value = { ...view.value, [key]:result }
    } catch (issue) {
      if (ticket === revision) view.value = { ...view.value, [key + 'Error']:errorText(issue) }
    }
  }
  try {
    switch (active.name) {
      case 'home':
        await Promise.all([add('gallery', feed('wallpapers')), add('status', feed('status')),
          signedIn.value ? add('analytics', service('analytics')) : Promise.resolve()])
        break
      case 'work': {
        let offset = 0
        let result
        do {
          result = signedIn.value ? await service('repositories', { offset }) : await request('repositories', { offset })
          if (ticket !== revision) return
          view.value.repositories = [...(view.value.repositories || []), ...(result.items || [])]
          offset += 100
        } while (result.more)
        break
      }
      case 'messages': viewIf(ticket, await (signedIn.value ? service('messages') : request('messages'))); break
      case 'account': if (signedIn.value) viewIf(ticket, await service('account')); break
      case 'status': viewIf(ticket, await feed('status')); break
      case 'analytics': if (signedIn.value) await add('analytics', service('analytics')); break
      case 'projects': if (signedIn.value) viewIf(ticket, await service('projects')); break
      case 'project':
        if (signedIn.value) {
          const result = await service('project', { id:active.item })
          viewIf(ticket, result)
          if (ticket === revision && result.project?.analytics) await add('analytics', service('analytics'))
        }
        break
      case 'blog': if (signedIn.value) viewIf(ticket, await service('blog')); break
      case 'dns': if (signedIn.value) await list('domains', 'DomainList'); break
      case 'records': if (signedIn.value) await list('records', 'RecordList', domainPayload()); break
      case 'edge': if (signedIn.value) await list('zones', 'Zones'); break
      case 'zone': if (signedIn.value) await zoneList(); break
      case 'edgeRecords': if (signedIn.value) await list('edgeRecords', 'DnsRecords', zonePayload()); break
    }
  } catch (issue) {
    if (ticket === revision) error.value = errorText(issue)
  } finally {
    if (ticket === revision) loading.value = false
  }
}

function viewIf(ticket, result) {
  if (ticket === revision) view.value = result
}

async function list(operation, key, data = {}, offset = 0) {
  const ticket = revision
  const result = await service(operation, { ...data, offset })
  if (ticket !== revision) return
  const items = result[key] || []
  view.value = { items:offset ? [...(view.value.items || []), ...items] : items,
    more:items.length === 50, next:offset + items.length, list:{ operation, key, data } }
}

function domainPayload() { return { domain:current.value.item?.Name, domainId:current.value.item?.DomainId } }
function zonePayload() { return { zone:current.value.item?.ZoneId } }
function zoneList() {
  return zoneTab.value === 'acceleration' ? list('acceleration', 'AccelerationDomains', zonePayload())
    : list('purgeHistory', 'Tasks', zonePayload())
}

function changeZone(value) {
  zoneTab.value = value
  load()
}

async function nextPage() {
  if (loading.value || !view.value.list) return
  const ticket = revision
  const currentList = view.value.list
  loading.value = true
  try { await list(currentList.operation, currentList.key, currentList.data, view.value.next) }
  catch (issue) { if (ticket === revision) error.value = errorText(issue) }
  finally { if (ticket === revision) loading.value = false }
}

function report(hostname = 'yaoxi.wiki') {
  bingSite.value = hostname
  enter('analytics')
}

function editRecord(record) {
  const edge = name.value === 'edgeRecords'
  form.value = { name:record?.Name || '', type:record?.Type || 'A',
    value:edge ? record?.Content || '' : record?.Value || '',
    line:edge ? record?.Location || 'Default' : record?.Line || '默认',
    ttl:record?.TTL == null ? '' : String(record.TTL),
    mx:(edge ? record?.Priority : record?.MX) == null ? '' : String(edge ? record.Priority : record.MX) }
  dialog.value = { type:'record', title:record ? '编辑记录' : '新增记录', record, edge }
}

function recordStatus(record) {
  const edge = name.value === 'edgeRecords'
  const enabled = String(record.Status).toLowerCase() === 'disable'
  confirm(enabled ? '启用 DNS 记录' : '暂停 DNS 记录', record.Name, () =>
    service(edge ? 'edgeRecordStatus' : 'recordStatus', { ...(edge ? zonePayload() : domainPayload()), recordId:record.RecordId, enabled }))
}

function confirm(title, description, perform) { dialog.value = { type:'confirm', title, description, perform } }

function possibleLines() {
  service('lines', domainPayload()).then(value => {
    dialog.value = { type:'lines', title:'可用线路', description:(value.LineList || []).map(line => line.Name).join('、') || '暂无线路' }
  }).catch(issue => { toast.value = errorText(issue) })
}

function approve(item, action) {
  confirm(action === 'approve' ? '确认通过' : '确认拒绝', item.body, () => service('moderate', { id:item.id, action }))
}

const originDialog = () => { form.value = { origin:account.origin }; dialog.value = {type:'origin', title:'Hub API 地址'} }
const purgeDialog = () => { form.value = { url:'' }; dialog.value = {type:'purge', title:'清除 URL 缓存'} }

async function submit() {
  if (saving.value || !dialog.value) return
  const panel = dialog.value
  if (panel.type === 'record') {
    const { ttl, mx, ...values } = form.value
    if (!values.name || !values.type || !values.value || !values.line ||
        !/^\d+$/.test(String(ttl)) || Number(ttl) <= 0 || (mx !== '' && !/^\d+$/.test(String(mx)))) {
      toast.value = '请填写完整的 DNS 记录。'
      return
    }
    const data = { ...(panel.edge ? zonePayload() : domainPayload()), ...values, type:values.type.toUpperCase(), ttl:Number(ttl) }
    if (mx !== '') data.mx = Number(mx)
    if (panel.record) {
      data.recordId = panel.record.RecordId
      data.status = panel.record.Status
      data.weight = panel.record.Weight
    }
    const existing = panel.record ? '原记录：' + panel.record.Name + ' → ' + (panel.edge ? panel.record.Content : panel.record.Value) + '\n' : ''
    confirm('确认 DNS 变更', existing + values.name + ' · ' + values.type + ' → ' + values.value +
      '\n线路 ' + values.line + ' · TTL ' + ttl, () => service(panel.edge ? 'edgeRecordSave' : 'recordSave', data))
    return
  }
  if (panel.type === 'purge') {
    const target = form.value.url.trim()
    if (!/^https?:\/\//i.test(target)) { toast.value = '请输入完整 URL。'; return }
    confirm('确认清除缓存', target, () => service('purge', { ...zonePayload(), url:target }))
    return
  }
  saving.value = true
  try {
    if (panel.type === 'origin') Object.assign(account, await request('configure', { url:form.value.origin }))
    else if (panel.type === 'confirm') {
      const result = await panel.perform()
      toast.value = result.JobId ? '已提交任务 ' + result.JobId : '操作成功'
    }
    dialog.value = null
    await load()
  } catch (issue) { toast.value = errorText(issue) }
  finally { saving.value = false }
}

async function login() {
  try {
    await request('signIn')
    account.pending = true
  } catch (issue) { toast.value = errorText(issue) }
}

async function poll(retries = 8) {
  if (!account.pending || polling) return
  polling = true
  try {
    const result = await request('poll')
    Object.assign(account, result)
    if (!result.pending) await load()
    else if (retries > 1) setTimeout(() => poll(retries - 1), 1000)
  } catch (issue) {
    account.pending = false
    toast.value = errorText(issue)
  } finally { polling = false }
}

async function logout() {
  try { Object.assign(account, await request('logout')); await load() }
  catch (issue) { toast.value = errorText(issue) }
}

function points(rows) {
  if (!rows?.length) return ''
  const max = Math.max(1, ...rows.map(row => row.value))
  return rows.map((row, i) => `${3 + i * 294 / Math.max(1, rows.length - 1)},${54 - (row.value / max) * 49}`).join(' ')
}

onMounted(async () => {
  try { await info() } catch (issue) { error.value = errorText(issue) }
  await load()
})
window.addEventListener('hub-resume', () => poll())
window.addEventListener('hub-session-expired', async () => {
  try {
    Object.assign(account, await request('info'))
    if (signedIn.value) return
    dialog.value = null
    toast.value = '登录已失效，请重新登录。'
    await load()
  } catch (issue) { toast.value = errorText(issue) }
})
</script>

<template>
  <header class="header">
    <div class="brand"><span class="brand-mark" aria-hidden="true">YX</span>Yaoxi Hub</div>
    <Button class="topbar-btn" label="yaoxi.wiki ↗" variant="ghost" @click="open('https://yaoxi.wiki')" />
  </header>

  <main class="content">
    <div v-if="titles[name] || name !== 'home'" class="page-head">
      <div class="row">
        <Button v-if="titles[name]" class="pager" label="← 返回" variant="outline" @click="back" />
        <h1 v-if="name !== 'home'">{{ titles[name] || ({ work:'工作台', messages:'消息', account:'账号统一中心' })[name] }}</h1>
      </div>
    </div>

    <Alert v-if="toast" :description="toast" closable @close="toast = ''" />
    <Alert v-if="error" type="error" :description="error"><Button label="重试" variant="outline" @click="load" /></Alert>
    <Skeleton v-if="loading && name !== 'home' && !view.items" />

    <template v-if="name === 'home'">
      <section class="panel console-hero">
        <div class="panel-body">
          <div class="console-hero-top">
            <div class="stack" style="gap:4px">
              <h1>Yaoxi Hub 控制台</h1>
              <p class="muted">站点监控、项目构建、流量数据与云服务统一入口</p>
            </div>
            <span class="pill" :class="signedIn ? 'pill-ok' : 'pill-muted'">
              {{ signedIn ? '已登录 · ' + account.account : '未登录' }}
            </span>
          </div>
          <div class="row">
            <Button label="打开工作台 →" @click="enter('work', null, true)" />
            <Button v-if="!signedIn" label="账号登录" variant="outline" @click="enter('account', null, true)" />
          </div>
        </div>
      </section>

      <div class="kpi-grid">
        <button type="button" class="kpi" @click="enter('status')">
          <span class="kpi-label">站点监控</span>
          <strong>{{ view.status ? statusSummary.healthy + ' / ' + statusSummary.total : '—' }}</strong>
          <span class="kpi-sub">{{ view.status ? statusSummary.projects + ' 个项目' : view.statusError || '正在探测…' }}</span>
        </button>
        <button type="button" class="kpi" @click="report()">
          <span class="kpi-label">Umami 7 天浏览</span>
          <strong>{{ umami?.status === 'available' ? localized(umami.pageviews) : '—' }}</strong>
          <span class="kpi-sub">{{ umami?.status === 'available' ? '访客 ' + localized(umami.visitors) : signedIn ? view.analyticsError || (umami ? sourceStatus(umami) : '读取中') : '登录后查看' }}</span>
        </button>
        <button type="button" class="kpi" @click="report()">
          <span class="kpi-label">Bing 7 天点击</span>
          <strong>{{ bing?.sites?.[0]?.periods ? localized(bing.sites[0].periods['7d'].clicks) : '—' }}</strong>
          <span class="kpi-sub">{{ bing?.sites?.[0]?.periods ? date(bing.sites[0].periods['7d'].endAt) : signedIn ? view.analyticsError || (bing ? sourceStatus(bing) : '读取中') : '登录后查看' }}</span>
        </button>
        <button type="button" class="kpi" @click="enter('work', null, true)">
          <span class="kpi-label">云服务管理</span>
          <strong>2 项</strong>
          <span class="kpi-sub">DNSPod · EdgeOne</span>
        </button>
      </div>

      <section class="panel">
        <div class="panel-head">
          <h2>站点直达</h2>
          <span class="count">{{ sites.length }} 个站点</span>
        </div>
        <div class="panel-body">
          <div class="tile-grid">
            <button v-for="[label,url] in sites" :key="url" type="button" class="tile-btn" @click="open(url)">
              <strong>{{ label }}</strong>
              <span class="mono">{{ host(url) }}</span>
            </button>
          </div>
        </div>
      </section>

      <section class="panel">
        <div class="panel-head">
          <h2>快捷管理</h2>
          <span class="pill pill-active">腾讯云</span>
        </div>
        <div class="panel-body">
          <div class="tile-grid">
            <button v-for="[label,detail,page] in cloud" :key="page" type="button" class="tile-btn" @click="enter(page)">
              <strong>{{ label }}</strong>
              <span>{{ detail }}</span>
            </button>
          </div>
        </div>
      </section>

      <section class="panel">
        <div class="panel-head">
          <h2>壁纸精选</h2>
          <span v-if="view.gallery?.items?.length" class="count">{{ view.gallery.items.length }} 张</span>
        </div>
        <div class="panel-body">
          <div v-if="view.gallery?.items?.length" class="photos">
            <button v-for="item in view.gallery.items" :key="item.url" type="button" class="photo-tile" @click="open(item.url)">
              <div class="photo-frame"><FxImage :src="item.image" :alt="item.title?.startsWith('file_') ? '壁纸预览' : item.title" width="100%" height="100%" fit="cover" /></div>
            </button>
          </div>
          <Skeleton v-else-if="loading && !view.galleryError" />
          <Alert v-else :description="view.galleryError || '暂无公开壁纸'" />
        </div>
      </section>
    </template>

    <template v-else-if="name === 'work'">
      <section class="panel">
        <div class="panel-head"><h2>运维与运营</h2></div>
        <div class="panel-body">
          <div class="tile-grid">
            <button type="button" class="tile-btn" @click="enter('projects')">
              <strong>项目详情</strong><span>站点与发布</span>
            </button>
            <button type="button" class="tile-btn" @click="enter('blog')">
              <strong>博客运营</strong><span>草稿、发布与审核</span>
            </button>
            <button v-for="[label,detail,page] in cloud" :key="page" type="button" class="tile-btn" @click="enter(page)">
              <strong>{{ label }}</strong><span>{{ detail }}</span>
            </button>
          </div>
        </div>
      </section>

      <section class="panel">
        <div class="panel-head">
          <h2>GitHub 仓库</h2>
          <span v-if="view.repositories" class="count">{{ visibleRepos.length }} 个仓库</span>
        </div>
        <div class="panel-body">
          <Input v-model="query" placeholder="搜索仓库名称" aria-label="搜索仓库名称" clearable />
          <div v-if="visibleRepos.length" class="list-stack">
            <button v-for="item in visibleRepos" :key="item.name" type="button" class="list-row list-row--interactive" @click="open(item.url)">
              <div class="list-row-head">
                <span class="list-row-title mono">{{ item.name }}</span>
                <span class="pill" :class="item.private ? 'pill-active' : 'pill-muted'">{{ item.private ? '私有' : '公开' }}</span>
              </div>
              <span class="muted mono">{{ host(item.url) }}</span>
            </button>
          </div>
          <Empty v-else-if="view.repositories" description="没有匹配的仓库" />
        </div>
      </section>
    </template>

    <template v-else-if="name === 'messages'">
      <section class="panel">
        <div class="panel-head">
          <h2>站点、构建与云操作日志</h2>
          <span v-if="view.items" class="count">{{ view.items.length }} 条</span>
        </div>
        <div class="panel-body">
          <div v-if="view.items?.length" class="list-stack">
            <component :is="item.url || item.projectId ? 'button' : 'div'" v-for="item in view.items" :key="item.title + item.time"
              :type="item.url || item.projectId ? 'button' : undefined"
              class="log-item" :class="{ 'list-row--interactive': Boolean(item.url || item.projectId) }"
              @click="item.url ? open(item.url) : item.projectId && enter('project', item.projectId)">
              <div class="list-row-head">
                <span class="list-row-title">{{ item.title }}</span>
                <span class="muted mono">{{ date(item.time) }}</span>
              </div>
              <p v-if="item.detail" class="muted">{{ item.detail }}</p>
            </component>
          </div>
          <Empty v-else-if="view.items" description="暂无站点、构建或云操作提醒" />
        </div>
      </section>
    </template>

    <template v-else-if="name === 'account'">
      <section class="panel">
        <div class="panel-head">
          <h2>统一账号</h2>
          <span class="pill" :class="signedIn ? 'pill-ok' : 'pill-muted'">{{ signedIn ? '已登录' : '未登录' }}</span>
        </div>
        <div class="panel-body">
          <div class="kv-row">
            <span class="kv-key">当前账号</span>
            <span class="kv-val mono">{{ account.account || '使用系统安全标签页登录' }}</span>
          </div>
          <div class="row">
            <Button v-if="signedIn" label="退出登录" variant="outline" @click="logout" />
            <Button v-else label="登录" @click="login" />
            <Button v-if="account.pending" label="检查登录结果" variant="outline" @click="poll(1)" />
          </div>
        </div>
      </section>

      <section class="panel">
        <div class="panel-head">
          <h2>服务配置与授权</h2>
          <Button label="修改 API" variant="outline" @click="originDialog" />
        </div>
        <div class="panel-body">
          <div class="kv-list">
            <div class="kv-row">
              <span class="kv-key">Hub API 地址</span>
              <span class="kv-val mono">{{ account.origin || '未配置' }}</span>
            </div>
            <template v-if="signedIn">
              <div class="kv-row">
                <span class="kv-key">腾讯云</span>
                <span class="pill" :class="view.tencentConfigured ? 'pill-ok' : 'pill-warning'">
                  {{ view.tencentConfigured ? '已配置' : '未配置' }}
                </span>
              </div>
              <div class="kv-row">
                <span class="kv-key">GitHub</span>
                <span class="pill" :class="view.githubPrivateConfigured ? 'pill-ok' : 'pill-muted'">
                  {{ view.githubPrivateConfigured ? '已授权私有仓库' : '公开仓库' }}
                </span>
              </div>
            </template>
          </div>
        </div>
      </section>
    </template>

    <template v-else-if="name === 'status'">
      <section v-for="item in view.items || []" :key="item.id" class="panel">
        <div class="panel-head">
          <h2>{{ item.name }}</h2>
          <Button label="详情 →" variant="outline" @click="enter('project', item.id)" />
        </div>
        <div class="panel-body">
          <div class="list-stack">
            <div v-for="check in item.checks" :key="check.url" class="list-row">
              <div class="list-row-head">
                <span class="list-row-title">{{ check.name }}</span>
                <span class="pill" :class="statusPill(check.status)">{{ statusOf(check) }}</span>
              </div>
              <span class="muted mono">{{ projectChecks(check) }}</span>
            </div>
          </div>
        </div>
      </section>
    </template>

    <template v-else-if="name === 'analytics'">
      <div class="row">
        <Button label="Umami 大盘 ↗" variant="outline" @click="open('https://umami.yaoxi.wiki')" />
        <Button label="Bing 大盘 ↗" variant="outline" @click="open('https://bing.yaoxi.wiki')" />
      </div>
      <template v-if="signedIn">
        <Alert v-if="view.analyticsError" type="error" :description="view.analyticsError" />
        <section v-if="umami" class="panel">
          <div class="panel-head">
            <div>
              <h2>Umami · 博客访问</h2>
              <p class="panel-sub">{{ umami.status === 'available' ? dateRange(umami) : sourceStatus(umami) }}</p>
            </div>
            <span class="pill" :class="umami.status === 'available' ? 'pill-ok' : 'pill-muted'">
              {{ umami.status === 'available' ? '可用' : '不可用' }}
            </span>
          </div>
          <div v-if="umami.status === 'available'" class="panel-body">
            <div class="kpi-grid kpi-grid--3">
              <div class="kpi kpi--static"><span class="kpi-label">页面浏览</span><strong>{{ localized(umami.pageviews) }}</strong></div>
              <div class="kpi kpi--static"><span class="kpi-label">访客</span><strong>{{ localized(umami.visitors) }}</strong></div>
              <div class="kpi kpi--static"><span class="kpi-label">会话</span><strong>{{ localized(umami.visits) }}</strong></div>
            </div>
            <h3>每日浏览量</h3>
            <svg v-if="umami.trend?.length" class="trend" viewBox="0 0 300 60" preserveAspectRatio="none" role="img" aria-label="Umami 每日浏览趋势"><polyline :points="points(umami.trend)" /></svg>
            <p v-else class="muted">{{ umami.trend ? '暂无报表' : '暂时无法读取趋势' }}</p>
            <h3>热门页面</h3>
            <div v-if="umami.topPages?.length" class="kv-list">
              <div v-for="item in umami.topPages" :key="item.name" class="kv-row">
                <span class="kv-key mono">{{ item.name }}</span>
                <span class="kv-val mono">{{ localized(item.value) }}</span>
              </div>
            </div>
            <p v-else class="muted">{{ umami.topPages ? '暂无排行' : '暂时无法读取排行' }}</p>
          </div>
        </section>

        <section v-if="bing" class="panel">
          <div class="panel-head">
            <div>
              <h2>Bing · 搜索表现</h2>
              <p class="panel-sub">{{ bing.status === 'available' ? dateRange(bingStats) : sourceStatus(bing) }}</p>
            </div>
            <span class="pill" :class="bing.status === 'available' ? 'pill-ok' : 'pill-muted'">
              {{ bing.status === 'available' ? '可用' : '不可用' }}
            </span>
          </div>
          <div v-if="bing.status === 'available'" class="panel-body">
            <div class="row">
              <Select v-model="bingSite" :options="bingOptions" placeholder="选择站点" />
              <Select v-model="period" :options="[{label:'7 天',value:'7d'},{label:'28 天',value:'28d'}]" />
            </div>
            <template v-if="bingStats">
              <div class="kpi-grid kpi-grid--3">
                <div class="kpi kpi--static"><span class="kpi-label">点击</span><strong>{{ localized(bingStats.clicks) }}</strong></div>
                <div class="kpi kpi--static"><span class="kpi-label">展示</span><strong>{{ localized(bingStats.impressions) }}</strong></div>
                <div class="kpi kpi--static"><span class="kpi-label">点击率</span><strong>{{ bingStats.ctr == null ? '—' : bingStats.ctr.toFixed(2) + '%' }}</strong></div>
              </div>
              <h3>每日点击量</h3>
              <svg v-if="bingStats.trend?.length" class="trend" viewBox="0 0 300 60" preserveAspectRatio="none" role="img" aria-label="Bing 每日点击趋势"><polyline :points="points(bingStats.trend)" /></svg>
              <h3>热门搜索词</h3>
              <div v-if="bingStats.topQueries?.length" class="kv-list">
                <div v-for="item in bingStats.topQueries" :key="item.name" class="kv-row">
                  <span class="kv-key">{{ item.name }}</span>
                  <span class="kv-val mono">{{ localized(item.value) }} 次点击</span>
                </div>
              </div>
              <p v-else class="muted">{{ bingStats.topQueries ? '暂无排行' : '暂时无法读取排行' }}</p>
            </template>
            <p v-else class="muted">{{ sourceStatus(selectedBing) }}</p>
          </div>
        </section>
      </template>
    </template>

    <template v-else-if="name === 'projects'">
      <section class="panel">
        <div class="panel-head">
          <h2>已接入项目</h2>
          <span v-if="view.items" class="count">{{ view.items.length }} 个</span>
        </div>
        <div class="panel-body">
          <div class="list-stack">
            <button v-for="item in view.items || []" :key="item.id" type="button" class="list-row list-row--interactive" @click="enter('project', item.id)">
              <div class="list-row-head">
                <span class="list-row-title">{{ item.name }}</span>
                <span class="muted mono">{{ host(item.url) }}</span>
              </div>
            </button>
          </div>
        </div>
      </section>
    </template>

    <template v-else-if="name === 'project' && view.project">
      <section class="panel">
        <div class="panel-head">
          <div>
            <h2>{{ view.project.name }}</h2>
            <p class="panel-sub mono">{{ view.project.host }}</p>
          </div>
          <Button label="访问站点 ↗" variant="outline" @click="open(view.project.url)" />
        </div>
        <div v-if="view.monitor" class="panel-body">
          <div class="list-stack">
            <div v-for="check in view.monitor.checks" :key="check.url" class="list-row">
              <div class="list-row-head">
                <span class="list-row-title">{{ check.name }}</span>
                <span class="pill" :class="statusPill(check.status)">{{ statusOf(check) }}</span>
              </div>
              <span class="muted mono">{{ projectChecks(check) }}</span>
            </div>
          </div>
        </div>
      </section>

      <section v-if="view.github" class="panel">
        <div class="panel-head">
          <h2>GitHub 构建与发布</h2>
          <Button label="仓库 ↗" variant="outline" @click="open(view.github.repoUrl)" />
        </div>
        <div class="panel-body">
          <div class="list-stack">
            <button v-if="view.github.latestRun" type="button" class="list-row list-row--interactive" @click="open(view.github.latestRun.url)">
              <div class="list-row-head">
                <span class="list-row-title">最近构建</span>
                <span class="pill" :class="runPill(view.github.latestRun)">{{ runState(view.github.latestRun) }}</span>
              </div>
              <span class="muted">{{ view.github.latestRun.title }}</span>
            </button>
            <div v-else-if="view.github.workflowStatus === 'unavailable'" class="list-row">
              <span class="list-row-title">构建记录</span>
              <span class="muted">暂时无法读取</span>
            </div>
            <button v-if="view.github.latestFailure" type="button" class="list-row list-row--interactive" @click="open(view.github.latestFailure.step?.url || view.github.latestFailure.url)">
              <div class="list-row-head">
                <span class="list-row-title">最近失败步骤</span>
                <span class="pill pill-locked">失败</span>
              </div>
              <span class="muted">{{ view.github.latestFailure.step?.name || view.github.latestFailure.title }}</span>
            </button>
            <button v-if="view.github.release" type="button" class="list-row list-row--interactive" @click="open(view.github.release.url)">
              <div class="list-row-head">
                <span class="list-row-title">最新版本</span>
                <span class="pill pill-active mono">{{ view.github.release.tag }}</span>
              </div>
              <span class="muted mono">{{ date(view.github.release.publishedAt) }}</span>
            </button>
          </div>
        </div>
      </section>

      <section class="panel">
        <div class="panel-head">
          <h2>DNSPod</h2>
          <Button label="管理解析 →" variant="outline" @click="enter(view.dns?.domain ? 'records' : 'dns', view.dns?.domain)" />
        </div>
        <div class="panel-body">
          <div v-if="view.dns?.records?.length" class="kv-list">
            <div v-for="record in view.dns.records" :key="record.type + record.value" class="kv-row">
              <span class="pill pill-muted mono">{{ record.type }}</span>
              <span class="kv-val mono">{{ record.value }} · TTL {{ record.ttl }}</span>
            </div>
          </div>
          <p v-else class="muted">{{ view.dns?.status === 'unavailable' ? '暂时无法读取' : '未找到关联记录' }}</p>
        </div>
      </section>

      <section class="panel">
        <div class="panel-head">
          <h2>EdgeOne</h2>
          <Button label="管理站点 →" variant="outline" @click="enter(view.edge?.site ? 'zone' : 'edge', view.edge?.site)" />
        </div>
        <div class="panel-body">
          <p class="aside">{{ view.edge?.site ? view.edge.site.ZoneName + ' · ' + view.edge.enabled : view.edge?.status === 'unavailable' ? '暂时无法读取' : '未找到对应加速域名' }}</p>
        </div>
      </section>

      <section v-if="view.project.analytics" class="panel">
        <div class="panel-head">
          <h2>流量与搜索</h2>
          <Button label="完整报表 →" variant="outline" @click="report(view.project.host)" />
        </div>
        <div class="panel-body">
          <p v-if="umami?.status === 'available' && umami.name === view.project.host" class="aside">Umami · 近 7 天浏览 {{ localized(umami.pageviews) }} · 访客 {{ localized(umami.visitors) }}</p>
          <p v-for="item in bing?.sites?.filter(entry => entry.name === view.project.host && entry.periods) || []" :key="item.name" class="aside">Bing · 7 天点击 {{ localized(item.periods['7d'].clicks) }} · 展示 {{ localized(item.periods['7d'].impressions) }}</p>
        </div>
      </section>

      <section v-if="view.project.id === 'blog'" class="panel">
        <div class="panel-head">
          <h2>博客运营</h2>
          <Button label="进入运营 →" variant="outline" @click="enter('blog')" />
        </div>
      </section>
    </template>

    <template v-else-if="name === 'blog'">
      <div class="row"><Button label="打开发布编辑器 ↗" variant="outline" @click="open('https://blog.yaoxi.wiki/admin/')" /></div>
      <template v-if="signedIn && view.posts">
        <section class="panel">
          <div class="panel-head"><h2>仓库草稿</h2></div>
          <div class="panel-body">
            <div v-if="view.posts.drafts?.length" class="list-stack">
              <button v-for="item in view.posts.drafts" :key="item.slug" type="button" class="list-row list-row--interactive" @click="open('https://blog.yaoxi.wiki/admin/')">
                <span class="list-row-title">{{ item.title }}</span>
              </button>
            </div>
            <Empty v-else :description="view.posts.status === 'available' ? '暂无已同步的仓库草稿' : '暂时无法读取草稿'" />
          </div>
        </section>

        <section class="panel">
          <div class="panel-head"><h2>最近发布</h2></div>
          <div class="panel-body">
            <div v-if="view.posts.published?.length" class="list-stack">
              <button v-for="item in view.posts.published" :key="item.slug" type="button" class="list-row list-row--interactive"
                @click="open('https://blog.yaoxi.wiki/posts/' + item.slug.split('/').map(encodeURIComponent).join('/') + '/')">
                <div class="list-row-head">
                  <span class="list-row-title">{{ item.title }}</span>
                  <span class="muted mono">{{ date(item.published) }}</span>
                </div>
              </button>
            </div>
            <Empty v-else description="暂无发布记录" />
          </div>
        </section>

        <section class="panel">
          <div class="panel-head">
            <h2>待审评论与弹幕</h2>
            <span v-if="view.pending" class="count">{{ view.pending.length }} 条</span>
          </div>
          <div class="panel-body">
            <div v-if="view.pending?.length" class="list-stack">
              <div v-for="item in view.pending" :key="item.id" class="list-row">
                <div class="list-row-head"><span class="list-row-title">{{ item.author }}</span></div>
                <p class="aside">{{ item.body }}</p>
                <div class="row">
                  <Button label="通过" @click="approve(item,'approve')" />
                  <Button label="拒绝" variant="outline" @click="approve(item,'reject')" />
                </div>
              </div>
            </div>
            <Empty v-else :description="view.pending ? '暂无待审条目' : '暂时无法读取队列'" />
          </div>
        </section>
      </template>
    </template>

    <template v-else-if="name === 'dns' || name === 'edge'">
      <section class="panel">
        <div class="panel-head">
          <h2>{{ name === 'dns' ? 'DNSPod 域名列表' : 'EdgeOne 站点列表' }}</h2>
          <Button label="控制台 ↗" variant="outline" @click="open(consoleUrls[name])" />
        </div>
        <div class="panel-body">
          <div v-if="view.items?.length" class="list-stack">
            <button v-for="item in view.items" :key="item.DomainId || item.ZoneId" type="button"
              class="list-row list-row--interactive" @click="enter(name === 'dns' ? 'records' : 'zone', item)">
              <div class="list-row-head">
                <span class="list-row-title mono">{{ item.Name || item.ZoneName }}</span>
                <span class="pill pill-muted">{{ item.Status || item.ActiveStatus }}</span>
              </div>
            </button>
          </div>
          <Empty v-else-if="view.items && !loading" description="暂无记录" />
        </div>
      </section>
    </template>

    <template v-else-if="signedIn && (name === 'records' || name === 'edgeRecords')">
      <section class="panel">
        <div class="panel-head">
          <h2>解析记录</h2>
          <div class="row">
            <Button label="新增记录" @click="editRecord(null)" />
            <Button v-if="name === 'records'" label="可用线路" variant="outline" @click="possibleLines" />
          </div>
        </div>
        <div class="panel-body">
          <div v-if="view.items?.length" class="list-stack">
            <div v-for="item in view.items" :key="item.RecordId" class="list-row">
              <div class="list-row-head">
                <span class="list-row-title mono">{{ item.Name }} · {{ item.Type }}</span>
                <span class="pill" :class="recordPill(item.Status)">{{ item.Status }}</span>
              </div>
              <span class="aside mono">{{ item.Value || item.Content }}</span>
              <span class="muted mono">{{ (item.Line || item.Location || '') + ' · TTL ' + item.TTL }}</span>
              <div v-if="!item.DefaultNS" class="row">
                <Button label="编辑" variant="outline" @click="editRecord(item)" />
                <Button :label="String(item.Status).toLowerCase() === 'disable' ? '启用' : '暂停'" variant="outline" @click="recordStatus(item)" />
              </div>
            </div>
          </div>
          <Empty v-else-if="view.items && !loading" description="暂无记录" />
        </div>
      </section>
    </template>

    <template v-else-if="signedIn && name === 'zone'">
      <section class="panel">
        <div class="panel-head">
          <div>
            <h2 class="mono">{{ current.item.ZoneName }}</h2>
            <p class="panel-sub">接入方式 · {{ current.item.Type }}</p>
          </div>
          <div class="row">
            <Button label="清除 URL 缓存" @click="purgeDialog" />
            <Button v-if="current.item.Type === 'full'" label="托管 DNS" variant="outline" @click="enter('edgeRecords',current.item)" />
          </div>
        </div>
        <div class="panel-body">
          <Tabs :model-value="zoneTab" :options="[{ label:'加速域名', value:'acceleration' },{ label:'近 6 天缓存任务', value:'history' }]" @update:model-value="changeZone" />
          <div v-if="view.items?.length" class="list-stack">
            <div v-for="(item,index) in view.items" :key="(item.DomainName || item.JobId) + index" class="list-row">
              <div class="list-row-head">
                <span class="list-row-title mono">{{ item.DomainName || item.Target || item.JobId }}</span>
                <span class="pill pill-muted">{{ item.DomainStatus || item.Status }}</span>
              </div>
            </div>
          </div>
          <Empty v-else-if="view.items && !loading" description="暂无记录" />
        </div>
      </section>
    </template>

    <section v-if="privatePages.includes(name) && !signedIn" class="panel">
      <div class="panel-head"><h2>登录后查看</h2></div>
      <div class="panel-body">
        <p class="muted">此页面需要连接统一账号中心凭据。</p>
        <div class="row"><Button label="前往账号统一中心" @click="enter('account',null,true)" /></div>
      </div>
    </section>

    <Button v-if="view.more" label="加载更多" variant="outline" :loading="loading" @click="nextPage" />
  </main>

  <nav class="navigation" aria-label="底部导航">
    <Tabs :model-value="selected" :options="tabs" variant="pill" :appear="false" @update:model-value="enter($event,null,true)" />
  </nav>

  <Dialog :open="Boolean(dialog)" :title="dialog?.title" :description="dialog?.description" :loading="saving"
    :mask-closable="!saving" :closable="!saving" :show-confirm="dialog?.type !== 'lines'"
    :confirm-text="dialog?.type === 'record' || dialog?.type === 'purge' ? '预览变更' : '确认'"
    cancel-text="取消" @update:open="value => { if (!value && !saving) dialog = null }" @confirm="submit">
    <div v-if="dialog?.type === 'origin'" class="form"><label>服务地址<Input v-model="form.origin" placeholder="https://hub-api.yaoxi.wiki" /></label></div>
    <div v-if="dialog?.type === 'purge'" class="form"><label>缓存目标<Input v-model="form.url" placeholder="https://" /></label></div>
    <div v-if="dialog?.type === 'record'" class="form">
      <label>主机记录<Input v-model="form.name" /></label><label>记录类型<Input v-model="form.type" /></label>
      <label>记录值<Input v-model="form.value" /></label><label>线路<Input v-model="form.line" /></label>
      <label>TTL（秒）<Input v-model="form.ttl" inputmode="numeric" /></label>
      <label>MX 优先级<Input v-model="form.mx" inputmode="numeric" /></label>
    </div>
  </Dialog>
</template>
