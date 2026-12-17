<script setup>
import { ref, computed } from 'vue'

const babyTypes = [
  {
    id: 'angel',
    name: '天使型宝宝',
    en: 'Angel Baby',
    desc: '作息规律、情绪稳定，吃睡都很省心，属于传说中的「报恩宝宝」。',
    traits: ['容易哄睡', '情绪稳定', '适应力强'],
    color: '#ffd6e0'
  },
  {
    id: 'explorer',
    name: '探索型宝宝',
    en: 'Explorer',
    desc: '好奇心旺盛，看到什么都想摸一摸、尝一尝，精力充沛停不下来。',
    traits: ['好奇心强', '精力旺盛', '爱动手'],
    color: '#d6ecff'
  },
  {
    id: 'social',
    name: '社交型宝宝',
    en: 'Social Baby',
    desc: '见人就笑，谁抱都可以，是小区里最受欢迎的小明星。',
    traits: ['爱笑', '不怕生', '爱互动'],
    color: '#ffe9c7'
  },
  {
    id: 'sensitive',
    name: '敏感型宝宝',
    en: 'Sensitive Baby',
    desc: '对环境变化很敏锐，需要更多陪伴和安全感，但心思特别细腻。',
    traits: ['感知敏锐', '需要陪伴', '情感细腻'],
    color: '#e4ddff'
  },
  {
    id: 'dramatic',
    name: '戏精型宝宝',
    en: 'Dramatic Baby',
    desc: '情绪表达夸张，哭和笑都很有戏，天生自带表演天赋。',
    traits: ['表情丰富', '情绪外放', '存在感强'],
    color: '#d9f3e3'
  },
  {
    id: 'foodie',
    name: '干饭型宝宝',
    en: 'Little Foodie',
    desc: '对吃有着超强执念，看到奶瓶和辅食就两眼放光，胃口极好。',
    traits: ['胃口好', '不挑食', '爱干饭'],
    color: '#ffe2d6'
  }
]

const selectedId = ref('')
const selected = computed(() => babyTypes.find((t) => t.id === selectedId.value))

function pick(id) {
  selectedId.value = selectedId.value === id ? '' : id
}
</script>

<template>
  <main class="page">
    <header class="hero">
      <p class="eyebrow">BABY TYPE</p>
      <h1>你家宝宝是哪一型？</h1>
      <p class="subtitle">六种常见宝宝类型，点一点卡片，看看哪个最像你家娃。</p>
    </header>

    <ul class="grid">
      <li
        v-for="item in babyTypes"
        :key="item.id"
        class="card"
        :class="{ active: selectedId === item.id }"
        :style="{ '--accent': item.color }"
        @click="pick(item.id)"
      >
        <span class="dot"></span>
        <h2>{{ item.name }}</h2>
        <p class="en">{{ item.en }}</p>
        <p class="desc">{{ item.desc }}</p>
        <div class="tags">
          <span v-for="t in item.traits" :key="t" class="tag">{{ t }}</span>
        </div>
      </li>
    </ul>

    <section v-if="selected" class="result">
      <p class="result-label">你的选择</p>
      <p class="result-value">{{ selected.name }}</p>
      <p class="result-desc">{{ selected.desc }}</p>
    </section>
    <p v-else class="hint">还没有选择，点一张卡片试试。</p>
  </main>
</template>

<style scoped>
.page {
  min-height: 100vh;
  padding: 48px 24px 64px;
  box-sizing: border-box;
  background: #fdfaf7;
  color: #33302e;
  font-family: 'PingFang SC', 'Microsoft YaHei', system-ui, -apple-system, sans-serif;
}

.hero {
  max-width: 860px;
  margin: 0 auto 36px;
  text-align: center;
}

.eyebrow {
  margin: 0 0 10px;
  font-size: 12px;
  letter-spacing: 0.28em;
  color: #b9a89c;
}

.hero h1 {
  margin: 0 0 12px;
  font-size: 32px;
  font-weight: 700;
  letter-spacing: 0.02em;
}

.subtitle {
  margin: 0;
  font-size: 14px;
  color: #8a8078;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 18px;
  max-width: 960px;
  margin: 0 auto;
  padding: 0;
  list-style: none;
}

.card {
  position: relative;
  padding: 22px 20px 20px;
  border: 1px solid #ece4dd;
  border-radius: 16px;
  background: #fff;
  cursor: pointer;
  transition: transform 0.18s ease, box-shadow 0.18s ease, border-color 0.18s ease;
}

.card:hover {
  transform: translateY(-3px);
  box-shadow: 0 10px 24px rgba(180, 160, 145, 0.16);
}

.card.active {
  border-color: var(--accent);
  box-shadow: 0 12px 28px rgba(180, 160, 145, 0.22);
}

.dot {
  display: block;
  width: 38px;
  height: 38px;
  margin-bottom: 14px;
  border-radius: 50%;
  background: var(--accent);
}

.card h2 {
  margin: 0 0 4px;
  font-size: 17px;
  font-weight: 600;
}

.en {
  margin: 0 0 12px;
  font-size: 11px;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  color: #b9a89c;
}

.desc {
  margin: 0 0 16px;
  font-size: 13px;
  line-height: 1.7;
  color: #6f6862;
}

.tags {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}

.tag {
  padding: 3px 9px;
  font-size: 11px;
  color: #7d736b;
  background: #f7f1ec;
  border-radius: 999px;
}

.result {
  max-width: 620px;
  margin: 40px auto 0;
  padding: 24px 26px;
  border-radius: 16px;
  background: #fff;
  border: 1px solid #ece4dd;
  text-align: center;
}

.result-label {
  margin: 0 0 6px;
  font-size: 12px;
  letter-spacing: 0.2em;
  color: #b9a89c;
}

.result-value {
  margin: 0 0 10px;
  font-size: 22px;
  font-weight: 700;
}

.result-desc {
  margin: 0;
  font-size: 13px;
  line-height: 1.7;
  color: #6f6862;
}

.hint {
  margin: 40px 0 0;
  text-align: center;
  font-size: 13px;
  color: #b9a89c;
}

@media (max-width: 480px) {
  .page {
    padding: 32px 16px 48px;
  }
  .hero h1 {
    font-size: 24px;
  }
}
</style>
