<script setup>
import { computed, ref } from 'vue'

const SIGNATURE = 'مع تحيات إدارة 👑Vanden💧Reich🪽'
const STORAGE_KEY = 'yoru_event_counter_v1'

const players = ref([])
const history = ref([])
const processedMessages = ref([])
const inputText = ref('')
const searchText = ref('')
const activeTab = ref('home')
const replyText = ref('')
const replyType = ref('success')

function saveData() {
  localStorage.setItem(STORAGE_KEY, JSON.stringify({
    players: players.value,
    history: history.value,
    processedMessages: processedMessages.value
  }))
}

function loadData() {
  try {
    const saved = JSON.parse(localStorage.getItem(STORAGE_KEY) || '{}')
    players.value = Array.isArray(saved.players) ? saved.players : []
    history.value = Array.isArray(saved.history) ? saved.history : []
    processedMessages.value = Array.isArray(saved.processedMessages) ? saved.processedMessages : []
  } catch {
    players.value = []
    history.value = []
    processedMessages.value = []
  }
}
loadData()

function normalizeName(name) {
  return String(name || '').trim()
    .replace(/[\u064B-\u065F\u0670]/g, '')
    .replace(/[أإآٱ]/g, 'ا')
    .replace(/ى/g, 'ي')
    .replace(/ؤ/g, 'و')
    .replace(/ئ/g, 'ي')
    .replace(/\s+/g, ' ')
    .toLowerCase()
}

function formatPoints(points) {
  return Number(points || 0).toLocaleString('en-US')
}

function parseK(value) {
  return Math.round(Number(String(value).replace(',', '.')) * 1000)
}

function snapshot() {
  return JSON.stringify({
    players: players.value,
    history: history.value,
    processedMessages: processedMessages.value
  })
}

function reply(message, type = 'success') {
  replyText.value = message
  replyType.value = type
}

function findPlayer(name) {
  const key = normalizeName(name)
  return players.value.find(player => normalizeName(player.name) === key)
}

function ensurePlayer(name) {
  const cleanName = String(name || '').trim()
  if (!cleanName) return null
  let player = findPlayer(cleanName)
  if (!player) {
    player = { id: `${Date.now()}-${Math.random()}`, name: cleanName, points: 0 }
    players.value.push(player)
  }
  return player
}

const ranking = computed(() => [...players.value].sort((a, b) => b.points - a.points))
const totalPoints = computed(() => players.value.reduce((sum, player) => sum + player.points, 0))
const filteredPlayers = computed(() => {
  const query = normalizeName(searchText.value)
  return ranking.value.filter(player => normalizeName(player.name).includes(query))
})

function showAllPoints() {
  if (!players.value.length) return 'لا يوجد أعضاء مسجلون حتى الآن.'
  return ranking.value.map((player, index) =>
    `${index + 1}. ${player.name}: ${formatPoints(player.points)}`
  ).join('\n')
}

function addPoints(name, amount) {
  if (!Number.isFinite(amount) || amount <= 0) return false
  const player = ensurePlayer(name)
  if (!player) return false
  player.points += amount
  saveData()
  return true
}

function removePoints(name, amount) {
  const player = findPlayer(name)
  if (!player || !Number.isFinite(amount) || amount <= 0 || player.points < amount) return false
  player.points -= amount
  saveData()
  return true
}

function processResults(message) {
  const regex = /#\s*([^#\d]+?)\s*(\d+(?:[.,]\d+)?)\s*k/giu
  const matches = [...message.matchAll(regex)]
  if (!matches.length) {
    reply('❌ لم يتم العثور على نتائج صحيحة.', 'error')
    return
  }

  const results = matches.map(match => ({
    name: match[1].trim(),
    points: parseK(match[2])
  }))

  if (results.some(item => !item.name || !Number.isFinite(item.points) || item.points <= 0)) {
    reply('❌ توجد نتيجة غير صحيحة.', 'error')
    return
  }

  const fingerprint = results
    .map(item => `${normalizeName(item.name)}:${item.points}`)
    .sort()
    .join('|')

  if (processedMessages.value.includes(fingerprint)) {
    reply('❌ هذه النتائج مسجلة من قبل.', 'error')
    return
  }

  const before = snapshot()
  const grouped = new Map()
  for (const item of results) {
    const key = normalizeName(item.name)
    const existing = grouped.get(key)
    if (existing) existing.points += item.points
    else grouped.set(key, { name: item.name, points: item.points })
  }

  for (const item of grouped.values()) addPoints(item.name, item.points)
  processedMessages.value.push(fingerprint)
  history.value.push({
    id: `${Date.now()}-${Math.random()}`,
    type: 'event',
    results: [...grouped.values()],
    before,
    date: new Date().toLocaleString('ar-EG')
  })
  saveData()
  reply('Done✅️ تم تسجيل النتائج بنجاح.')
}

function processCommand(command) {
  const text = command.trim()

  if (text === '.بوت' || text === '.مساعدة') {
    activeTab.value = 'commands'
    reply('مرحبًا بك في قائمة أوامر YORU.')
    return
  }
  if (text === '.الحسبة' || text === '.ترتيب') {
    reply(showAllPoints())
    return
  }
  if (text === '.أفضل 10') {
    const top = ranking.value.slice(0, 10)
    reply(top.map((p, i) => `${i + 1}. ${p.name}: ${formatPoints(p.points)}`).join('\n') || 'لا توجد نتائج.')
    return
  }

  let match = text.match(/^\.رصيد\s+(.+)$/u)
  if (match) {
    const player = findPlayer(match[1])
    reply(player ? `${player.name}: ${formatPoints(player.points)} نقطة` : 'العضو غير موجود.', player ? 'success' : 'error')
    return
  }

  match = text.match(/^\.إضافة نقاط\s+(.+?)\s+(\d+(?:[.,]\d+)?k?)$/iu)
  if (match) {
    const raw = match[2].toLowerCase()
    const amount = raw.endsWith('k') ? parseK(raw.slice(0, -1)) : Number(raw)
    reply(addPoints(match[1], amount) ? 'تمت إضافة النقاط بنجاح ✅' : '❌ تعذر إضافة النقاط.', amount > 0 ? 'success' : 'error')
    return
  }

  match = text.match(/^\.حذف نقاط\s+(.+?)\s+(\d+(?:[.,]\d+)?k?)$/iu)
  if (match) {
    const raw = match[2].toLowerCase()
    const amount = raw.endsWith('k') ? parseK(raw.slice(0, -1)) : Number(raw)
    const ok = removePoints(match[1], amount)
    reply(ok ? 'تم حذف النقاط بنجاح ✅' : '❌ العضو غير موجود أو رصيده غير كافٍ.', ok ? 'success' : 'error')
    return
  }

  if (text.startsWith('#')) {
    processResults(text)
    return
  }
  reply('❌ أمر غير معروف. اكتب .مساعدة', 'error')
}

function send() {
  const text = inputText.value.trim()
  if (!text) return
  processCommand(text)
  inputText.value = ''
}

function addMember() {
  const name = window.prompt('اكتب اسم العضو:')
  if (!name?.trim()) return
  ensurePlayer(name)
  saveData()
  reply(`تمت إضافة ${name.trim()} ✅`)
}

function deleteMember(name) {
  if (!window.confirm(`هل تريد حذف ${name} وكل نقاطه؟`)) return
  players.value = players.value.filter(player => normalizeName(player.name) !== normalizeName(name))
  saveData()
  reply(`تم حذف ${name}.`)
}

function clearAllData() {
  if (!window.confirm('سيتم حذف جميع الأعضاء والسجلات. هل أنت متأكد؟')) return
  players.value = []
  history.value = []
  processedMessages.value = []
  saveData()
  reply('تم تصفير البيانات.')
}
</script>

<template>
  <div class="yoru-app" dir="rtl">
    <header class="topbar">
      <div class="brand">
        <span class="brand-icon">⚔️</span>
        <div><h1>YORU</h1><small>يورو | EVENT COUNTER</small></div>
      </div>
      <span class="status">● LOCAL MODE</span>
    </header>

    <main class="container">
      <section class="hero">
        <div class="hero-art">
          <div class="hero-mark">戦</div>
          <div class="hero-copy">
            <span class="eyebrow">WAR DEVIL</span>
            <h2>مرحباً بك في عالم يورو</h2>
            <p>نظام إدارة وحساب نقاط الفعاليات.</p>
            <button @click="activeTab = 'commands'">عرض الأوامر ⚔️</button>
          </div>
        </div>
      </section>

      <nav class="navigation">
        <button :class="{ active: activeTab === 'home' }" @click="activeTab = 'home'">الرئيسية</button>
        <button :class="{ active: activeTab === 'players' }" @click="activeTab = 'players'">الأعضاء</button>
        <button :class="{ active: activeTab === 'commands' }" @click="activeTab = 'commands'">الأوامر</button>
        <button :class="{ active: activeTab === 'history' }" @click="activeTab = 'history'">السجل</button>
      </nav>

      <section v-if="activeTab === 'home'" class="content">
        <h2>لوحة التحكم</h2>
        <div class="stats">
          <div class="stat-card"><span>عدد الأعضاء</span><strong>{{ players.length }}</strong></div>
          <div class="stat-card"><span>إجمالي النقاط</span><strong>{{ formatPoints(totalPoints) }}</strong></div>
          <div class="stat-card"><span>العمليات المسجلة</span><strong>{{ history.length }}</strong></div>
        </div>
        <div class="actions">
          <button @click="addMember">＋ إضافة عضو</button>
          <button class="secondary" @click="clearAllData">تصفير البيانات</button>
        </div>
      </section>

      <section v-if="activeTab === 'players'" class="content">
        <div class="section-heading">
          <h2>⚔️ قائمة المحاربين</h2>
          <button @click="addMember">＋ عضو</button>
        </div>
        <input v-model="searchText" placeholder="ابحث عن عضو..." class="search-input" />
        <div v-if="filteredPlayers.length" class="player-list">
          <div v-for="(player, index) in filteredPlayers" :key="player.id" class="player-card">
            <span class="player-rank">{{ index + 1 }}</span>
            <span class="player-name">{{ player.name }}</span>
            <strong>{{ formatPoints(player.points) }}</strong>
            <button class="delete-button" @click="deleteMember(player.name)">حذف</button>
          </div>
        </div>
        <p v-else class="empty">لا يوجد أعضاء مسجلون حتى الآن.</p>
      </section>

      <section v-if="activeTab === 'commands'" class="content">
        <h2>📜 قائمة أوامر YORU</h2>
        <div class="command-list">
          <div class="command-card"><code>.بوت</code><span>عرض قائمة الأوامر</span></div>
          <div class="command-card"><code>.رصيد اسم</code><span>عرض رصيد عضو</span></div>
          <div class="command-card"><code>.الحسبة</code><span>عرض نقاط الجميع</span></div>
          <div class="command-card"><code>.ترتيب</code><span>ترتيب الأعضاء تنازليًا</span></div>
          <div class="command-card"><code>.أفضل 10</code><span>أفضل عشرة أعضاء</span></div>
          <div class="command-card"><code>.إضافة نقاط اسم 50k</code><span>إضافة نقاط لعضو</span></div>
          <div class="command-card"><code>.حذف نقاط اسم 50k</code><span>حذف نقاط من عضو</span></div>
          <div class="command-card"><code>#ديو 50k</code><span>تسجيل نتائج فعالية</span></div>
          <div class="command-card"><code>.مساعدة</code><span>عرض المساعدة</span></div>
        </div>
      </section>

      <section v-if="activeTab === 'history'" class="content">
        <h2>سجل العمليات</h2>
        <div v-if="history.length" class="history-list">
          <article v-for="entry in [...history].reverse()" :key="entry.id" class="history-card">
            <strong>{{ entry.date }}</strong>
            <p v-for="result in entry.results" :key="result.name">{{ result.name }} — {{ formatPoints(result.points) }} نقطة</p>
          </article>
        </div>
        <p v-else class="empty">لا توجد عمليات مسجلة.</p>
      </section>

      <section class="message-box">
        <h3>تجربة الأوامر</h3>
        <input v-model="inputText" placeholder="اكتب أمرًا أو نتائج مثل #ديو 50k" class="search-input" @keyup.enter="send" />
        <button class="send-button" @click="send">تنفيذ الأمر</button>
        <div v-if="replyText" class="reply" :class="replyType">{{ replyText }}</div>
      </section>

      <footer>{{ SIGNATURE }}<p>YORU BOT © 2026 — نسخة محلية تجريبية</p></footer>
    </main>
  </div>
</template>
