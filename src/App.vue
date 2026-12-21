<template>
  <div class="page-wrapper">
    <!-- Header -->
    <header class="header">
      <div class="header-container">
        <div class="logo">
          <div class="logo-icon">
            <svg viewBox="0 0 40 40" width="38" height="38" fill="none">
              <path d="M8 10C14 6 22 8 24 16C26 24 20 32 12 30C6 28 4 16 8 10Z" fill="#7d2c3d"/>
              <path d="M22 8C28 6 36 12 34 20C32 28 22 28 18 22C14 16 16 10 22 8Z" fill="#a33b50"/>
              <circle cx="14" cy="14" r="3" fill="#f9dfa8"/>
              <circle cx="25" cy="16" r="3.5" fill="#f9dfa8"/>
              <circle cx="18" cy="23" r="2.5" fill="#f9dfa8"/>
              <circle cx="28" cy="23" r="2" fill="#f9dfa8"/>
            </svg>
          </div>
          <span class="logo-text">KidsConnect</span>
        </div>
      </div>
    </header>

    <!-- Main Content Background -->
    <main class="main-bg">
      <div class="container">
        <!-- Top Controls -->
        <div class="top-controls">
          <div class="search-box">
            <svg class="search-icon" viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="#555" stroke-width="2">
              <circle cx="11" cy="11" r="7" />
              <line x1="16.5" y1="16.5" x2="21" y2="21" stroke-linecap="round" />
            </svg>
            <input
              v-model="searchQuery"
              type="text"
              placeholder="Поиск"
              class="search-input"
            />
          </div>

          <div class="filter-tabs">
            <button
              v-for="tab in tabs"
              :key="tab"
              :class="['tab-btn', { active: activeTab === tab }]"
              @click="activeTab = tab"
            >
              {{ tab }}
            </button>
          </div>

          <button class="map-btn">
            <span>На карте</span>
            <svg viewBox="0 0 24 24" width="16" height="16" fill="#6b1d2f">
              <path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5A2.5 2.5 0 1 1 12 6.5a2.5 2.5 0 0 1 0 5z"/>
            </svg>
          </button>
        </div>

        <!-- Content Grid -->
        <div class="content-layout">
          <!-- Left Column: Sections & Cards -->
          <div class="cards-column">
            <div v-for="section in filteredSections" :key="section.title" class="section-block">
              <h2 class="section-title">{{ section.title }}</h2>

              <div class="cards-list">
                <article v-for="(card, idx) in section.items" :key="idx" class="card">
                  <!-- Placeholder Image -->
                  <div class="card-image">
                    <svg viewBox="0 0 180 180" width="100%" height="100%">
                      <rect width="180" height="180" rx="24" fill="#bdbdbd" />
                      <circle cx="65" cy="55" r="16" fill="#ffffff" />
                      <path
                        d="M12 150 L65 85 L105 128 L132 98 L172 150 Z"
                        fill="#ffffff"
                        stroke="#ffffff"
                        stroke-width="6"
                        stroke-linejoin="round"
                      />
                    </svg>
                  </div>

                  <!-- Card Body -->
                  <div class="card-body">
                    <div class="card-header-row">
                      <div class="card-title-wrap">
                        <h3 class="card-title">{{ card.title }}</h3>
                        <span class="card-tag">{{ card.tag }}</span>
                      </div>

                      <div class="card-badges">
                        <span v-if="card.firstFree" class="badge badge-outline">
                          Первое бесплатно
                        </span>
                        <span v-if="card.badgeText" class="badge badge-pink">
                          {{ card.badgeText }}
                        </span>
                      </div>
                    </div>

                    <div class="card-info">
                      <div class="info-row">
                        <svg class="info-icon" viewBox="0 0 24 24" width="16" height="16" fill="#6b1d2f">
                          <path d="M12 12c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm0 2c-2.67 0-8 1.34-8 4v2h16v-2c0-2.66-5.33-4-8-4z"/>
                        </svg>
                        <span>{{ card.age }}</span>
                      </div>

                      <div class="info-row">
                        <svg class="info-icon" viewBox="0 0 24 24" width="16" height="16" fill="#6b1d2f">
                          <path d="M16 11c1.66 0 2.99-1.34 2.99-3S17.66 5 16 5c-1.66 0-3 1.34-3 3s1.34 3 3 3zm-8 0c1.66 0 2.99-1.34 2.99-3S9.66 5 8 5C6.34 5 5 6.34 5 8s1.34 3 3 3zm0 2c-2.33 0-7 1.17-7 3.5V19h14v-2.5c0-2.33-4.67-3.5-7-3.5zm8 0c-.29 0-.62.02-.97.05 1.16.84 1.97 1.97 1.97 3.45V19h6v-2.5c0-2.33-4.67-3.5-7-3.5z"/>
                        </svg>
                        <span>{{ card.address }}</span>
                      </div>

                      <div class="info-row">
                        <svg class="info-icon" viewBox="0 0 24 24" width="16" height="16" fill="#6b1d2f">
                          <path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5A2.5 2.5 0 1 1 12 6.5a2.5 2.5 0 0 1 0 5z"/>
                        </svg>
                        <span>{{ card.venue }}</span>
                      </div>

                      <div class="info-row schedule-row">
                        <svg class="info-icon" viewBox="0 0 24 24" width="16" height="16" fill="#6b1d2f">
                          <path d="M11.99 2C6.47 2 2 6.48 2 12s4.47 10 9.99 10C17.52 22 22 17.52 22 12S17.52 2 11.99 2zM12 20c-4.42 0-8-3.58-8-8s3.58-8 8-8 8 3.58 8 8-3.58 8-8 8zm.5-13H11v6l5.25 3.15.75-1.23-4.5-2.67z"/>
                        </svg>
                        <span class="days">{{ card.days }}</span>
                        <div class="time-slots">
                          <span v-for="(time, tIdx) in card.times" :key="tIdx" class="time-pill">
                            {{ time }}
                          </span>
                        </div>
                      </div>
                    </div>

                    <div class="card-footer">
                      <button class="details-btn">Подробнее</button>
                    </div>
                  </div>
                </article>
              </div>
            </div>
          </div>

          <!-- Right Column: Filters Sidebar -->
          <aside class="filters-sidebar">
            <h2 class="filters-title">Фильтры</h2>

            <div class="filters-panel">
              <!-- Age Filter -->
              <div class="filter-group">
                <label class="filter-label">Возраст</label>
                <div class="select-wrapper">
                  <span>Любой</span>
                  <svg viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="#333" stroke-width="2">
                    <polyline points="6 9 12 15 18 9" />
                  </svg>
                </div>
              </div>

              <!-- Gender Filter -->
              <div class="filter-group">
                <label class="filter-label">Пол</label>
                <div class="checkbox-row">
                  <label class="checkbox-label">
                    <input type="checkbox" checked />
                    <span class="custom-checkbox"></span>
                    Мужской
                  </label>
                  <label class="checkbox-label">
                    <input type="checkbox" checked />
                    <span class="custom-checkbox"></span>
                    Женский
                  </label>
                </div>
              </div>

              <!-- Catalog Filter -->
              <div class="filter-group">
                <label class="filter-label">Каталог</label>
                <div class="catalog-list">
                  <div v-for="cat in catalog" :key="cat.name" class="catalog-item">
                    <div class="catalog-header" @click="toggleCatalog(cat)">
                      <span class="catalog-name">
                        {{ cat.name }}
                        <span v-if="cat.count" class="catalog-count">{{ cat.count }}</span>
                      </span>
                      <svg
                        class="chevron"
                        :class="{ rotated: cat.open }"
                        viewBox="0 0 24 24"
                        width="14"
                        height="14"
                        fill="none"
                        stroke="#333"
                        stroke-width="2"
                      >
                        <polyline points="6 9 12 15 18 9" />
                      </svg>
                    </div>

                    <ul v-if="cat.open && cat.children" class="catalog-sublist">
                      <li v-for="sub in cat.children" :key="sub.name" class="catalog-subitem">
                        <span class="bullet">•</span>
                        <span>{{ sub.name }}</span>
                        <span class="sub-count">{{ sub.count }}</span>
                      </li>
                    </ul>
                  </div>
                </div>
              </div>
            </div>
          </aside>
        </div>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const searchQuery = ref('')
const activeTab = ref('Все')
const tabs = ['Все', 'Платные', 'Бесплатные']

const sections = ref([
  {
    title: 'Силовой спорт',
    items: [
      {
        title: 'Тяжелая атлетика (в Юбилейном мкр.)',
        tag: '#Тяжелая атлетика',
        age: '10-18 лет',
        address: 'г. Иркутск, Юбилейный мкр., стр. 49/1',
        venue: 'ФОК “Юбилейный”',
        days: 'Пн, Ср, Пт',
        times: ['09:00 - 10:30', '12:00 - 13:30', '18:00 - 19:30'],
        badgeText: 'Бесплатно',
        firstFree: false,
        isFree: true
      },
      {
        title: 'Тяжелая атлетика (на ул. Боткина)',
        tag: '#Тяжелая атлетика',
        age: '10-18 лет',
        address: 'г. Иркутск, Юбилейный мкр., стр. 49/1',
        venue: 'ФОК “Юбилейный”',
        days: 'Пн, Ср, Пт',
        times: ['09:00 - 10:30', '12:00 - 13:30'],
        badgeText: '500 руб.',
        firstFree: true,
        isFree: false
      },
      {
        title: 'Тяжелая атлетика (на ул. Норильской)',
        tag: '#Тяжелая атлетика',
        age: '10-18 лет',
        address: 'г. Иркутск, Юбилейный мкр., стр. 49/1',
        venue: 'ФОК “Юбилейный”',
        days: 'Пн, Ср, Пт',
        times: ['09:00 - 10:30', '12:00 - 13:30', '18:00 - 19:30'],
        badgeText: '3200 руб.   8 занятий',
        firstFree: true,
        isFree: false
      },
      {
        title: 'Пауэрлифтинг',
        tag: '#Пауэрлифтинг',
        age: '10-18 лет',
        address: 'г. Иркутск, Юбилейный мкр., стр. 49/1',
        venue: 'ФОК “Юбилейный”',
        days: 'Пн, Ср, Пт',
        times: ['09:00 - 10:30', '12:00 - 13:30', '18:00 - 19:30'],
        badgeText: 'Бесплатно',
        firstFree: false,
        isFree: true
      }
    ]
  },
  {
    title: 'Единоборства',
    items: [
      {
        title: 'Дзюдо',
        tag: '#Дзюдо',
        age: '6-18 лет',
        address: 'г Иркутск, ул Трудовая, д 115А',
        venue: 'СК "Вымпел"',
        days: 'Пн, Ср, Пт',
        times: ['09:00 - 10:30', '12:00 - 13:30', '18:00 - 19:30'],
        badgeText: 'Бесплатно',
        firstFree: false,
        isFree: true
      },
      {
        title: 'Вольная борьба (на ул. Норильская)',
        tag: '#Дзюдо',
        age: '6-18 лет',
        address: 'г Иркутск, ул Трудовая, д 115А',
        venue: 'СК "Вымпел"',
        days: 'Пн, Ср, Пт',
        times: ['09:00 - 10:30', '12:00 - 13:30', '18:00 - 19:30'],
        badgeText: '3200 руб.   месяц',
        firstFree: false,
        isFree: false
      }
    ]
  }
])

const filteredSections = computed(() => {
  return sections.value
    .map(section => {
      const items = section.items.filter(item => {
        const matchesSearch =
          item.title.toLowerCase().includes(searchQuery.value.toLowerCase()) ||
          item.tag.toLowerCase().includes(searchQuery.value.toLowerCase())

        if (!matchesSearch) return false
        if (activeTab.value === 'Бесплатные') return item.isFree
        if (activeTab.value === 'Платные') return !item.isFree
        return true
      })
      return { ...section, items }
    })
    .filter(section => section.items.length > 0)
})

const catalog = ref([
  {
    name: 'Силовой спорт',
    count: 3,
    open: true,
    children: [
      { name: 'Тяжелая атлетика', count: 3 },
      { name: 'Пауэрлифтинг', count: 1 }
    ]
  },
  {
    name: 'Единоборства',
    count: 2,
    open: true,
    children: [
      { name: 'Вольная борьба', count: 1 },
      { name: 'Дзюдо', count: 1 }
    ]
  },
  { name: 'ДПИ и ремесла', open: false },
  { name: 'Техническое конструирование', open: false },
  { name: 'Словесность', open: false },
  { name: 'Иностранные языки', open: false },
  { name: 'Развитие интеллекта', open: false },
  { name: 'Информационные технологии', open: false },
  { name: 'История и Традиции', open: false },
  { name: 'Педагогика', open: false },
  { name: 'Музыка и звук', open: false },
  { name: 'Пение', open: false },
  { name: 'Хореография(танцы)', open: false },
  { name: 'Зрелищные искусства', open: false },
  { name: 'Мода и стиль', open: false },
  { name: 'Познавательные развлечения', open: false },
  { name: 'Туризм', open: false },
  { name: 'Естественные науки', open: false },
  { name: 'Люди и животные', open: false },
  { name: 'Эстетические виды спорта', open: false },
  { name: 'Технические виды спорта', open: false },
  { name: 'Командно-игровой спорт', open: false },
  { name: 'Индивидуально игровой спорт', open: false },
  { name: 'Водные виды спорта', open: false }
])

const toggleCatalog = (cat) => {
  if (cat.children) {
    cat.open = !cat.open
  }
}
</script>

<style scoped>
.page-wrapper {
  min-height: 100vh;
  background: #ffffff;
  padding-top: 10px;
}

/* Header */
.header {
  background-color: #591c29;
  border-radius: 16px 16px 0 0;
  margin: 0 8px;
  height: 86px;
  display: flex;
  align-items: center;
}

.header-container {
  max-width: 1360px;
  width: 100%;
  margin: 0 auto;
  padding: 0 24px;
  display: flex;
  align-items: center;
}

.logo {
  display: flex;
  align-items: center;
  gap: 14px;
}

.logo-icon {
  display: flex;
  align-items: center;
  justify-content: center;
}

.logo-text {
  color: #ffffff;
  font-size: 28px;
  font-weight: 600;
  letter-spacing: 0.3px;
}

/* Main Background */
.main-bg {
  background-color: #f0f0f0;
  border-radius: 22px 22px 0 0;
  margin: 0 8px;
  padding: 32px 0 60px;
  min-height: calc(100vh - 96px);
}

.container {
  max-width: 1320px;
  margin: 0 auto;
  padding: 0 20px;
}

/* Top Controls */
.top-controls {
  display: flex;
  align-items: center;
  gap: 18px;
  margin-bottom: 26px;
}

.search-box {
  background: #ffffff;
  border-radius: 8px;
  height: 42px;
  width: 245px;
  display: flex;
  align-items: center;
  padding: 0 14px;
  gap: 10px;
}

.search-input {
  border: none;
  outline: none;
  width: 100%;
  font-size: 14px;
  color: #333;
}

.search-input::placeholder {
  color: #d88591;
}

.filter-tabs {
  display: flex;
  align-items: center;
  gap: 12px;
}

.tab-btn {
  border: none;
  background: transparent;
  padding: 10px 18px;
  border-radius: 8px;
  font-size: 14px;
  color: #3b3b3b;
  cursor: pointer;
  transition: background 0.2s;
}

.tab-btn.active {
  background: #ffffff;
  font-weight: 500;
}

.map-btn {
  margin-left: auto;
  background: #ffffff;
  border: none;
  border-radius: 8px;
  height: 42px;
  padding: 0 16px;
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 14px;
  color: #333;
  cursor: pointer;
}

/* Layout */
.content-layout {
  display: grid;
  grid-template-columns: 1fr 310px;
  gap: 48px;
  align-items: start;
}

/* Section & Cards */
.section-block {
  margin-bottom: 32px;
}

.section-title {
  font-size: 24px;
  font-weight: 600;
  color: #2b2b2b;
  margin-bottom: 18px;
}

.cards-list {
  display: flex;
  flex-direction: column;
  gap: 22px;
}

.card {
  background: #ffffff;
  border-radius: 12px;
  border-top: 2px solid #591c29;
  padding: 20px 24px;
  display: flex;
  gap: 24px;
  position: relative;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.03);
}

.card-image {
  width: 185px;
  height: 185px;
  flex-shrink: 0;
  border-radius: 24px;
  overflow: hidden;
}

.card-body {
  flex: 1;
  display: flex;
  flex-direction: column;
  padding-right: 160px;
}

.card-header-row {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 10px;
}

.card-title {
  font-size: 17px;
  font-weight: 600;
  color: #222;
  line-height: 1.35;
  margin-bottom: 6px;
}

.card-tag {
  font-size: 13px;
  color: #cf7c86;
  display: block;
}

.card-badges {
  position: absolute;
  top: 20px;
  right: 24px;
  display: flex;
  align-items: center;
  gap: 10px;
}

.badge {
  font-size: 12px;
  font-weight: 500;
  padding: 5px 12px;
  border-radius: 6px;
  white-space: pre;
}

.badge-pink {
  background-color: #dc6d78;
  color: #ffffff;
}

.badge-outline {
  background-color: #ffffff;
  color: #2b2b2b;
  border: 1px solid #dc6d78;
}

/* Card Info Rows */
.card-info {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin-top: 2px;
}

.info-row {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 14px;
  color: #3a3a3a;
}

.info-icon {
  flex-shrink: 0;
}

.schedule-row {
  margin-top: 4px;
  flex-wrap: wrap;
  gap: 8px;
}

.days {
  margin-right: 8px;
  font-size: 14px;
}

.time-slots {
  display: flex;
  align-items: center;
  gap: 12px;
  flex-wrap: wrap;
}

.time-pill {
  background-color: #f8dfaa;
  color: #333;
  font-size: 12.5px;
  padding: 6px 16px;
  border-radius: 6px;
  min-width: 118px;
  text-align: center;
}

/* Card Footer Button */
.card-footer {
  position: absolute;
  bottom: 20px;
  right: 24px;
}

.details-btn {
  background-color: #591c29;
  color: #ffffff;
  border: none;
  border-radius: 6px;
  padding: 11px 28px;
  font-size: 13px;
  font-weight: 500;
  cursor: pointer;
  transition: opacity 0.2s;
}

.details-btn:hover {
  opacity: 0.9;
}

/* Sidebar Filters */
.filters-title {
  font-size: 24px;
  font-weight: 600;
  color: #2b2b2b;
  margin-bottom: 18px;
}

.filters-panel {
  background: #ffffff;
  border-radius: 10px;
  border-top: 2px solid #591c29;
  padding: 22px 18px;
}

.filter-group {
  margin-bottom: 22px;
}

.filter-label {
  display: block;
  font-size: 14px;
  font-weight: 600;
  color: #333;
  margin-bottom: 10px;
}

.select-wrapper {
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1.5px solid #b56c77;
  padding: 4px 4px 8px 0;
  font-size: 14px;
  color: #444;
  cursor: pointer;
}

/* Checkboxes */
.checkbox-row {
  display: flex;
  align-items: center;
  gap: 20px;
}

.checkbox-label {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 13.5px;
  color: #3a3a3a;
  cursor: pointer;
}

.checkbox-label input {
  display: none;
}

.custom-checkbox {
  width: 15px;
  height: 15px;
  border-radius: 3px;
  border: 1px solid #591c29;
  display: inline-block;
  position: relative;
}

.checkbox-label input:checked + .custom-checkbox {
  background-color: #591c29;
}

.checkbox-label input:checked + .custom-checkbox::after {
  content: '';
  position: absolute;
  left: 4px;
  top: 1px;
  width: 4px;
  height: 8px;
  border: solid white;
  border-width: 0 2px 2px 0;
  transform: rotate(45deg);
}

/* Catalog Accordion */
.catalog-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.catalog-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  cursor: pointer;
  font-size: 14px;
  color: #3a3a3a;
  padding: 2px 0;
}

.catalog-name {
  display: flex;
  align-items: center;
  gap: 8px;
}

.catalog-count {
  color: #b55b68;
  font-size: 13px;
}

.chevron {
  transition: transform 0.2s;
}

.chevron.rotated {
  transform: rotate(180deg);
}

.catalog-sublist {
  list-style: none;
  margin-top: 8px;
  padding-left: 8px;
  display: flex;
  flex-direction: column;
  gap: 7px;
}

.catalog-subitem {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 13px;
  color: #4a4a4a;
}

.bullet {
  font-size: 14px;
  color: #4a4a4a;
}

.sub-count {
  color: #b55b68;
  font-size: 12.5px;
}

/* Responsive adjustments */
@media (max-width: 1100px) {
  .content-layout {
    grid-template-columns: 1fr;
  }
  .card-body {
    padding-right: 0;
  }
  .card-badges {
    position: static;
    margin-bottom: 10px;
  }
  .card-header-row {
    flex-direction: column;
  }
  .card {
    flex-wrap: wrap;
  }
}
</style>
