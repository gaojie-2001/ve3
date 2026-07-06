<script setup>
import heroImage from './assets/hotel-hero.png'

const bookingFields = [
  { label: '入住', value: '07月12日', hint: '周日' },
  { label: '退房', value: '07月15日', hint: '3晚' },
  { label: '客人', value: '2位成人', hint: '1间房' },
]

const rooms = [
  {
    name: '庭院景观大床房',
    size: '42m2',
    price: '¥1,280',
    tag: '含早餐',
    image:
      'https://images.unsplash.com/photo-1590490360182-c33d57733427?auto=format&fit=crop&w=1200&q=80',
  },
  {
    name: '行政露台套房',
    size: '68m2',
    price: '¥2,160',
    tag: '露台会客区',
    image:
      'https://images.unsplash.com/photo-1566665797739-1674de7a421a?auto=format&fit=crop&w=1200&q=80',
  },
  {
    name: '云端家庭套房',
    size: '86m2',
    price: '¥2,680',
    tag: '双卧布局',
    image:
      'https://images.unsplash.com/photo-1595576508898-0ad5c879a061?auto=format&fit=crop&w=1200&q=80',
  },
]

const services = [
  { title: '24小时礼宾', text: '行李、接送、城市预约一站式处理。' },
  { title: '云端餐厅', text: '本地食材与季节菜单，全天候客房送餐。' },
  { title: '恒温泳池', text: '室内泳池、热浴与独立更衣空间。' },
  { title: '灵活会议', text: '小型会谈、发布会与私宴皆可快速布置。' },
]

const stats = [
  { value: '4.9', label: '住客评分' },
  { value: '18min', label: '抵达机场' },
  { value: '126', label: '间客房' },
]
</script>

<template>
  <main class="page-shell">
    <section class="hero" :style="{ backgroundImage: `url(${heroImage})` }">
      <header class="site-header">
        <a class="brand" href="#" aria-label="云栖酒店首页">
          <span class="brand-mark">Y</span>
          <span>云栖酒店</span>
        </a>

        <nav class="nav-links" aria-label="主导航">
          <a href="#rooms">房型</a>
          <a href="#services">服务</a>
          <a href="#reviews">评价</a>
        </nav>

        <a class="outline-action" href="#booking">预订</a>
      </header>

      <div class="hero-content">
        <p class="eyebrow">Boutique Hotel · Hangzhou</p>
        <h1>在城市中心，留一晚安静的云端。</h1>
        <p class="hero-copy">
          云栖酒店以精品客房、庭院餐厅与细致礼宾服务，为商务与度假旅程留出从容节奏。
        </p>
      </div>

      <form id="booking" class="booking-bar" aria-label="酒店预订搜索">
        <label v-for="field in bookingFields" :key="field.label" class="booking-field">
          <span>{{ field.label }}</span>
          <strong>{{ field.value }}</strong>
          <small>{{ field.hint }}</small>
        </label>

        <button class="primary-action" type="button">
          查询空房
          <span aria-hidden="true">→</span>
        </button>
      </form>
    </section>

    <section class="intro-section" aria-label="酒店概览">
      <div class="intro-copy">
        <p class="eyebrow dark">Stay Slow</p>
        <h2>为一段不被打扰的入住体验而设计。</h2>
      </div>
      <div class="stats-row">
        <div v-for="item in stats" :key="item.label" class="stat-item">
          <strong>{{ item.value }}</strong>
          <span>{{ item.label }}</span>
        </div>
      </div>
    </section>

    <section id="rooms" class="content-section">
      <div class="section-heading">
        <p class="eyebrow dark">Rooms</p>
        <h2>精选房型</h2>
      </div>

      <div class="room-grid">
        <article v-for="room in rooms" :key="room.name" class="room-card">
          <img :src="room.image" :alt="room.name" />
          <div class="room-body">
            <div>
              <span class="room-tag">{{ room.tag }}</span>
              <h3>{{ room.name }}</h3>
              <p>{{ room.size }} · 高速网络 · 迷你吧 · 智能客控</p>
            </div>
            <div class="room-footer">
              <strong>{{ room.price }}<small>/晚起</small></strong>
              <button type="button" aria-label="查看房型详情">↗</button>
            </div>
          </div>
        </article>
      </div>
    </section>

    <section id="services" class="service-section">
      <div class="section-heading">
        <p class="eyebrow dark">Services</p>
        <h2>恰到好处的服务</h2>
      </div>

      <div class="service-grid">
        <article v-for="service in services" :key="service.title" class="service-item">
          <span aria-hidden="true"></span>
          <h3>{{ service.title }}</h3>
          <p>{{ service.text }}</p>
        </article>
      </div>
    </section>

    <section id="reviews" class="review-section">
      <div class="review-copy">
        <p class="eyebrow">Guest Notes</p>
        <blockquote>
          “位置很好，但更难得的是房间足够安静。晚餐、泳池和礼宾响应都很稳，适合认真休息一晚。”
        </blockquote>
        <cite>林女士 · 上海</cite>
      </div>
      <div class="review-panel">
        <span>今日可订</span>
        <strong>16间</strong>
        <a href="#booking">选择日期</a>
      </div>
    </section>

    <footer class="site-footer">
      <span>云栖酒店</span>
      <p>杭州市西湖区云栖路 88 号 · 0571-8888-2026</p>
    </footer>
  </main>
</template>
