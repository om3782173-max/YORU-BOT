<script setup>
import { ref, computed, watch, onMounted } from 'vue';

const STORAGE_KEY = 'yoru_bot_points_v1';

const defaultData = {
  groups: [
    {
      id: 'grp-1',
      name: 'نقابة YORU',
      members: [
        { id: 'm-1', name: 'أحمد منصور', points: 120 },
        { id: 'm-2', name: 'سارة علي', points: 85 },
        { id: 'm-3', name: 'كريم طارق', points: 40 }
      ]
    }
  ],
  selectedGroupId: 'grp-1'
};

const groups = ref([]);
const selectedGroupId = ref('');
const newGroupName = ref('');
const newMemberName = ref('');
const newMemberPoints = ref(0);
const searchQuery = ref('');
const customDelta = ref(10);
const statusMessage = ref('');

function notify(msg) {
  statusMessage.value = msg;
  setTimeout(() => {
    if (statusMessage.value === msg) statusMessage.value = '';
  }, 2500);
}

function loadState() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (raw) {
      const parsed = JSON.parse(raw);
      if (Array.isArray(parsed.groups) && parsed.groups.length > 0) {
        groups.value = parsed.groups;
        selectedGroupId.value = parsed.selectedGroupId || parsed.groups[0].id;
        return;
      }
    }
  } catch (e) {
    console.error('Failed to load YORU state:', e);
  }
  groups.value = structuredClone(defaultData.groups);
  selectedGroupId.value = defaultData.selectedGroupId;
}

onMounted(loadState);

watch(
  [groups, selectedGroupId],
  () => {
    try {
      localStorage.setItem(
        STORAGE_KEY,
        JSON.stringify({
          groups: groups.value,
          selectedGroupId: selectedGroupId.value
        })
      );
    } catch (e) {
      console.error('Failed to save YORU state:', e);
    }
  },
  { deep: true }
);

const activeGroup = computed(() => {
  return groups.value.find((g) => g.id === selectedGroupId.value) || groups.value[0] || null;
});

const filteredMembers = computed(() => {
  if (!activeGroup.value) return [];
  const q = searchQuery.value.trim().toLowerCase();
  const list = [...activeGroup.value.members].sort((a, b) => b.points - a.points);
  if (!q) return list;
  return list.filter((m) => m.name.toLowerCase().includes(q));
});

const totalGroupPoints = computed(() => {
  if (!activeGroup.value) return 0;
  return activeGroup.value.members.reduce((sum, m) => sum + Number(m.points || 0), 0);
});

function addGroup() {
  const name = newGroupName.value.trim();
  if (!name) return;
  const grp = {
    id: 'grp-' + Date.now(),
    name,
    members: []
  };
  groups.value.push(grp);
  selectedGroupId.value = grp.id;
  newGroupName.value = '';
  notify(`تم إنشاء مجموعة "${name}"`);
}

function addMember() {
  if (!activeGroup.value) return;
  const name = newMemberName.value.trim();
  if (!name) return;
  const pts = Number(newMemberPoints.value) || 0;
  activeGroup.value.members.push({
    id: 'm-' + Date.now() + '-' + Math.random().toString(36).slice(2, 6),
    name,
    points: pts
  });
  newMemberName.value = '';
  newMemberPoints.value = 0;
  notify(`تمت إضافة "${name}"`);
}

function adjustPoints(memberId, delta) {
  if (!activeGroup.value) return;
  const member = activeGroup.value.members.find((m) => m.id === memberId);
  if (!member) return;
  member.points = Number(member.points || 0) + Number(delta || 0);
}

function removeMember(memberId) {
  if (!activeGroup.value) return;
  activeGroup.value.members = activeGroup.value.members.filter((m) => m.id !== memberId);
  notify('تم حذف العضو');
}

function resetGroupPoints() {
  if (!activeGroup.value) return;
  activeGroup.value.members.forEach((m) => {
    m.points = 0;
  });
  notify('تم تصفير نقاط المجموعة');
}

function exportLeaderboardText() {
  if (!activeGroup.value) return;
  const sorted = [...activeGroup.value.members].sort((a, b) => b.points - a.points);
  const lines = [
    `🏆 ترتيب نقاط — ${activeGroup.value.name} (YORU)`,
    '────────────────────',
    ...sorted.map((m, idx) => `${idx + 1}. ${m.name} — ${m.points} نقطة`)
  ];
  const text = lines.join('\n');
  if (navigator.clipboard && navigator.clipboard.writeText) {
    navigator.clipboard.writeText(text).then(() => notify('تم نسخ الترتيب لرسالة واتساب'));
  } else {
    notify('تم تجهيز الترتيب');
  }
}
</script>

<template>
  <div dir="rtl" class="yoru-app">
    <header class="yoru-header">
      <div>
        <h1>YORU — لوحة نقاط المجموعات</h1>
        <p class="subtitle">إدارة الأعضاء والنقاط وتجهيز رسائل الترتيب لواتساب</p>
      </div>
      <span v-if="statusMessage" class="toast">{{ statusMessage }}</span>
    </header>

    <section class="card group-bar">
      <div class="group-select-row">
        <label for="groupSelect">المجموعة النشطة:</label>
        <select id="groupSelect" v-model="selectedGroupId">
          <option v-for="g in groups" :key="g.id" :value="g.id">
            {{ g.name }} ({{ g.members.length }})
          </option>
        </select>
        <button type="button" class="btn secondary" @click="exportLeaderboardText">
          نسخ ترتيب واتساب
        </button>
      </div>

      <form class="inline-form" @submit.prevent="addGroup">
        <input
          v-model="newGroupName"
          type="text"
          placeholder="اسم مجموعة واتساب جديدة..."
          aria-label="اسم مجموعة جديدة"
        />
        <button type="submit" class="btn primary">+ إضافة مجموعة</button>
      </form>
    </section>

    <template v-if="activeGroup">
      <section class="stats-grid">
        <div class="card stat">
          <span class="stat-label">عدد الأعضاء</span>
          <strong class="stat-value">{{ activeGroup.members.length }}</strong>
        </div>
        <div class="card stat">
          <span class="stat-label">إجمالي النقاط</span>
          <strong class="stat-value">{{ totalGroupPoints }}</strong>
        </div>
        <div class="card stat">
          <span class="stat-label">قيمة التعديل السريع</span>
          <input
            v-model.number="customDelta"
            type="number"
            class="delta-input"
            aria-label="قيمة التعديل السريع"
          />
        </div>
      </section>

      <section class="card">
        <h2>إضافة عضو جديد</h2>
        <form class="member-form" @submit.prevent="addMember">
          <input
            v-model="newMemberName"
            type="text"
            placeholder="اسم العضو أو لقبه..."
            required
          />
          <input
            v-model.number="newMemberPoints"
            type="number"
            placeholder="نقاط البداية"
          />
          <button type="submit" class="btn primary">إضافة عضو</button>
        </form>
      </section>

      <section class="card">
        <div class="list-toolbar">
          <input
            v-model="searchQuery"
            type="search"
            placeholder="ابحث عن عضو..."
            aria-label="بحث عن عضو"
          />
          <button type="button" class="btn danger" @click="resetGroupPoints">
            تصفير النقاط
          </button>
        </div>

        <div v-if="filteredMembers.length === 0" class="empty-state">
          لا يوجد أعضاء مطابقون للبحث في هذه المجموعة.
        </div>

        <ul v-else class="members-list">
          <li v-for="(member, index) in filteredMembers" :key="member.id" class="member-row">
            <div class="member-info">
              <span class="rank">#{{ index + 1 }}</span>
              <span class="member-name">{{ member.name }}</span>
              <span class="member-points">{{ member.points }} نقطة</span>
            </div>

            <div class="member-actions">
              <button
                type="button"
                class="btn success"
                @click="adjustPoints(member.id, customDelta)"
              >
                +{{ customDelta }}
              </button>
              <button
                type="button"
                class="btn warn"
                @click="adjustPoints(member.id, -customDelta)"
              >
                -{{ customDelta }}
              </button>
              <button
                type="button"
                class="btn icon-btn"
                title="حذف العضو"
                @click="removeMember(member.id)"
              >
                ✕
              </button>
            </div>
          </li>
        </ul>
      </section>
    </template>
  </div>
</template>

