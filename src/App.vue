<script setup>
import { computed, ref } from 'vue'

const activeFilter = ref('ทั้งหมด')
const showBannerMode = ref(false)
const brokenImages = ref(new Set())
const baseUrl = import.meta.env.BASE_URL

function makeFallbackSvg(title, area, colorA, colorB) {
  const svg = `<svg xmlns="http://www.w3.org/2000/svg" width="800" height="500" viewBox="0 0 800 500"><defs><linearGradient id="g" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="${colorA}"/><stop offset="100%" stop-color="${colorB}"/></linearGradient></defs><rect width="800" height="500" fill="url(#g)"/><circle cx="650" cy="110" r="95" fill="#fde047" fill-opacity="0.18"/><text x="48" y="250" fill="#ffffff" font-size="46" font-family="sans-serif" font-weight="700">${title}</text><text x="48" y="305" fill="#fde047" font-size="26" font-family="sans-serif">จังหวัดน่าน · ${area}</text></svg>`
  return `data:image/svg+xml;charset=UTF-8,${encodeURIComponent(svg)}`
}

const places = [
  {
    name: 'วัดภูมินทร์',
    category: 'วัด & วัฒนธรรม',
    area: 'ในเวียง',
    note: 'จิตรกรรมฝาผนังปู่ม่านย่าม่านและซุ้มจตุรมุข',
    photo: `${baseUrl}places/wat-phumin.jpg`,
    fallback: makeFallbackSvg('วัดภูมินทร์', 'ในเวียง', '#4c1d95', '#1e1b4b'),
  },
  {
    name: 'ดอยเสมอดาว',
    category: 'ธรรมชาติ & วิว',
    area: 'นาน้อย',
    note: 'จุดชมทะเลหมอก ดาวเต็มฟ้า และผาหัวสิงห์',
    photo: `${baseUrl}places/doi-samoe-dao.jpg`,
    fallback: makeFallbackSvg('ดอยเสมอดาว', 'นาน้อย', '#312e81', '#0f172a'),
  },
  {
    name: 'บ่อเกลือ',
    category: 'ชุมชน & วิถีชีวิต',
    area: 'บ่อเกลือ',
    note: 'บ่อเกลือสินเธาว์โบราณกลางหุบเขา',
    photo: `${baseUrl}places/bo-kluea.jpg`,
    fallback: makeFallbackSvg('บ่อเกลือ', 'บ่อเกลือ', '#581c87', '#713f12'),
  },
  {
    name: 'หมู่บ้านสะปัน',
    category: 'ธรรมชาติ & วิว', 
    area: 'บ่อเกลือ',
    note: 'ลำธารใส คาเฟ่ริมน้ำ และบรรยากาศเงียบสงบ',
    photo: `${baseUrl}places/sapan.jpg`,
    fallback: makeFallbackSvg('หมู่บ้านสะปัน', 'บ่อเกลือ', '#1e3a8a', '#3b0764'),
  },
  {
    name: 'ถนนหมายเลข 3',
    category: 'ธรรมชาติ & วิว',
    area: 'สันติสุข – บ่อเกลือ',
    note: 'เส้นทางโค้งสวยลัดเลาะสันเขาและป่าดิบชื้น',
    photo: `${baseUrl}places/road-3.jpg`,
    fallback: makeFallbackSvg('ถนนหมายเลข 3', 'สันติสุข–บ่อเกลือ', '#6b21a8', '#111827'),
  },
  {
    name: 'อุทยานแห่งชาติดอยภูคา',
    category: 'ชุมชน & วิถีชีวิต',
    area: 'ปัว',
    note: 'ยอดดอยสูงสุดของน่านและจุดชมชมพูภูคา',
    photo: `${baseUrl}places/doi-phu-kha.jpg`,
    fallback: makeFallbackSvg('ดอยภูคา', 'ปัว', '#7e22ce', '#422006'),
  },
]

const filters = ['ทั้งหมด', 'วัด & วัฒนธรรม', 'ธรรมชาติ & วิว', 'ชุมชน & วิถีชีวิต']

const filteredPlaces = computed(() => {
  if (activeFilter.value === 'ทั้งหมด') return places
  return places.filter((item) => item.category === activeFilter.value)
})

function onImageError(name) {
  const next = new Set(brokenImages.value)
  next.add(name)
  brokenImages.value = next
}

function imageSrc(place) {
  if (showBannerMode.value || brokenImages.value.has(place.name)) {
    return place.fallback
  }
  return place.photo
}
</script>

<template>
  <main class="page">
    <div class="glow glow-purple"></div>
    <div class="glow glow-yellow"></div>

    <section class="wrapper">
      <header class="hero">
        <span class="pill">Nan Travel Showcase</span>
        <h1>ที่เที่ยวในจังหวัดน่าน</h1>
        <p class="author">จัดทำโดย เกียรติศักดิ์ บุญมา</p>

        <div class="toolbar">
          <div class="filters" role="tablist" aria-label="หมวดหมู่สถานที่">
            <button
              v-for="filter in filters"
              :key="filter"
              type="button"
              class="chip"
              :class="{ active: activeFilter === filter }"
              @click="activeFilter = filter"
            >
              {{ filter }}
            </button>
          </div>

          <button
            type="button"
            class="toggle-btn"
            @click="showBannerMode = !showBannerMode"
          >
            {{ showBannerMode ? 'สลับเป็นรูปถ่าย' : 'สลับเป็นแบนเนอร์' }}
          </button>
        </div>
      </header>

      <ul class="grid">
        <li v-for="(place, index) in filteredPlaces" :key="place.name" class="card">
          <div class="media">
            <img
              :src="imageSrc(place)"
              :alt="place.name"
              loading="lazy"
              @error="onImageError(place.name)"
            >
            <span class="badge-area">{{ place.area }}</span>
          </div>

          <div class="body">
            <div class="card-top">
              <span class="index">{{ String(index + 1).padStart(2, '0') }}</span>
              <span class="tag">{{ place.category }}</span>
            </div>
            <h2>{{ place.name }}</h2>
            <p class="note">{{ place.note }}</p>
          </div>
        </li>
      </ul>
    </section>
  </main>
</template>

<style>
#app {
  max-width: 100% !important;
  width: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  display: block !important;
}
</style>

<style scoped>
.page {
  position: relative;
  min-height: 100vh;
  width: 100%;
  padding: 48px 24px;
  overflow: hidden;
  background: #0e0f14;
  color: #f8fafc;
  font-family: 'Sarabun', system-ui, sans-serif;
  box-sizing: border-box;
}

.glow {
  position: fixed;
  width: 360px;
  height: 360px;
  border-radius: 50%;
  filter: blur(135px);
  pointer-events: none;
  opacity: 0.22;
}

.glow-purple {
  top: -120px;
  left: 8%;
  background: #9333ea;
}

.glow-yellow {
  right: 8%;
  bottom: -140px;
  background: #eab308;
}

.wrapper {
  position: relative;
  width: 100%;
  max-width: 1120px;
  margin: 0 auto;
}

.hero {
  text-align: center;
  margin-bottom: 32px;
}

.pill {
  display: inline-block;
  padding: 6px 14px;
  border-radius: 999px;
  font-size: 0.82rem;
  font-weight: 600;
  color: #fde047;
  background: rgba(250, 204, 21, 0.12);
  border: 1px solid rgba(250, 204, 21, 0.35);
}

h1 {
  margin: 14px 0 6px;
  font-size: clamp(2rem, 4vw, 2.9rem);
  font-weight: 700;
  background: linear-gradient(90deg, #ffffff 0%, #e9d5ff 55%, #fde047 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.author {
  margin: 0 0 22px;
  color: #cbd5e1;
}

.toolbar {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
}

.filters {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 10px;
}

.chip {
  padding: 8px 16px;
  border-radius: 999px;
  border: 1px solid rgba(168, 85, 247, 0.35);
  background: rgba(255, 255, 255, 0.04);
  color: #e2e8f0;
  cursor: pointer;
  transition: all 0.2s ease;
}

.chip:hover {
  border-color: #fde047;
  color: #fde047;
}

.chip.active {
  background: linear-gradient(135deg, #7e22ce, #a855f7);
  border-color: #fde047;
  color: #ffffff;
  font-weight: 600;
}

.toggle-btn {
  padding: 6px 14px;
  border-radius: 999px;
  border: 1px solid rgba(250, 204, 21, 0.45);
  background: rgba(250, 204, 21, 0.12);
  color: #fde047;
  font-size: 0.85rem;
  cursor: pointer;
}

.grid {
  list-style: none;
  padding: 0;
  margin: 0;
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 20px;
}

@media (max-width: 900px) {
  .grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 600px) {
  .grid {
    grid-template-columns: minmax(0, 1fr);
  }
}

.card {
  display: flex;
  flex-direction: column;
  overflow: hidden;
  border-radius: 18px;
  background: rgba(24, 26, 36, 0.92);
  border: 1px solid rgba(255, 255, 255, 0.09);
  transition: transform 0.22s ease, border-color 0.22s ease, box-shadow 0.22s ease;
}

.card:hover {
  transform: translateY(-5px);
  border-color: rgba(250, 204, 21, 0.55);
  box-shadow: 0 16px 34px rgba(88, 28, 135, 0.35);
}

.media {
  position: relative;
  aspect-ratio: 16 / 10;
  background: linear-gradient(135deg, #3b0764, #1e1b4b 60%, #713f12);
  overflow: hidden;
}

.media img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  transition: transform 0.35s ease;
}

.card:hover .media img {
  transform: scale(1.05);
}

.badge-area {
  position: absolute;
  top: 10px;
  right: 10px;
  padding: 4px 10px;
  border-radius: 999px;
  font-size: 0.75rem;
  font-weight: 600;
  color: #fef08a;
  background: rgba(14, 15, 20, 0.78);
  border: 1px solid rgba(250, 204, 21, 0.35);
}

.body {
  display: flex;
  flex-direction: column;
  gap: 8px;
  padding: 18px 20px 22px;
  flex: 1;
}

.card-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 8px;
}

.index {
  font-size: 0.85rem;
  font-weight: 700;
  color: #c084fc;
}

h2 {
  margin: 0;
  font-size: 1.2rem;
}

.note {
  margin: 0;
  color: #cbd5e1;
  font-size: 0.92rem;
  line-height: 1.55;
}

.tag {
  padding: 3px 9px;
  border-radius: 8px;
  font-size: 0.75rem;
  color: #f3e8ff;
  background: rgba(147, 51, 234, 0.24);
}
</style>