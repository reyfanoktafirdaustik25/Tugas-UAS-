<template>
  <div class="dashboard-page">
    <div class="dashboard-shell">
      <aside class="sidebar">
        <div class="brand">
          <div class="brand-mark">S</div>
          <div class="brand-copy">
            <h2>Soul Parking</h2>
            <small>Management System</small>
          </div>
        </div>

        <nav class="menu" aria-label="Sidebar navigation">
          <div class="menu-section">
            <div
              v-for="item in menuItems"
              :key="item.label"
              class="menu-item"
              :class="{ active: item.active }"
            >
              <span class="menu-icon" v-html="item.icon"></span>
              <span>{{ item.label }}</span>
            </div>
          </div>
        </nav>
      </aside>

      <main class="main-panel">
        <header class="topbar">
          <div class="topbar-left">
            <button class="toggle-btn" aria-label="Sembunyikan menu">
              <svg viewBox="0 0 24 24" aria-hidden="true">
                <path d="M14 7l-5 5 5 5" />
              </svg>
            </button>
            <span class="topbar-label">Sembunyikan Menu</span>
          </div>

          <div class="topbar-right">
            <button class="locale-btn">Dki Jakarta</button>
            <div class="profile-box">
              <div class="avatar">H</div>
              <div class="profile-meta">
                <strong>Husein Damar</strong>
                <small>Supervisor</small>
              </div>
            </div>
          </div>
        </header>

        <section class="content-panel">
          <h1>Dashboard</h1>

          <div class="stats-grid">
            <article v-for="card in statCards" :key="card.label" class="stat-card" :class="card.tone">
              <div class="stat-header">
                <span>{{ card.label }}</span>
                <div class="stat-icon-wrap">
                  <svg viewBox="0 0 24 24" aria-hidden="true">
                    <path d="M7 7h10v10H7z" v-if="card.icon === 'square'" />
                    <path d="M5 15c2-5 5-7 10-9" v-else-if="card.icon === 'curve'" />
                    <path d="M7 12h10" v-else-if="card.icon === 'line'" />
                    <path d="M9 6h6v12H9z" v-else />
                  </svg>
                </div>
              </div>

              <div class="stat-body">
                <div class="stat-value">{{ card.value }}</div>
                <div class="stat-trend">
                  <span class="trend-arrow" v-if="card.direction === 'up'">↗</span>
                  <span class="trend-arrow" v-else>↘</span>
                  {{ card.change }}
                </div>
              </div>
            </article>
          </div>
        </section>
      </main>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Home',
  data() {
    return {
      menuItems: [
        { label: 'Dashboard', active: true, icon: '<svg viewBox="0 0 24 24" aria-hidden="true"><path d="M3 12.5V4h8.5v8.5H3zm9.5 0V4H21v8.5h-8.5zM3 20v-8.5h8.5V20H3zm9.5 0V11.5H21V20h-8.5z"/></svg>' },
        { label: 'Pelaporan', active: false, icon: '<svg viewBox="0 0 24 24" aria-hidden="true"><path d="M7 4h10l3 3v13H7zm2 0v5h6V4M9 12h6M9 16h6"/></svg>' },
        { label: 'Laporan Trafik', active: false, icon: '<svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 18h16M7 15V8m5 7V5m5 10v-4"/></svg>' },
        { label: 'Laporan Pendapatan', active: false, icon: '<svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 18V7l8-4 8 4v11M4 13h16M8 18v-5h8v5"/></svg>' },
        { label: 'Pengajuan', active: false, icon: '<svg viewBox="0 0 24 24" aria-hidden="true"><path d="M7 18h10M7 12h10M7 6h10M5 4h.01M5 10h.01M5 16h.01"/></svg>' },
        { label: 'Laporan Member', active: false, icon: '<svg viewBox="0 0 24 24" aria-hidden="true"><path d="M16 19v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2M8 9a4 4 0 0 0 0-8 4 4 0 0 0 0 8zm11 10v-2a4 4 0 0 0-3-3.87M19 1a4 4 0 0 1 0 8"/></svg>' },
        { label: 'Laporan Gaji', active: false, icon: '<svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 12h16M12 4v16M4 4h16v16H4z"/></svg>' },
        { label: 'Laporan Aplikasi', active: false, icon: '<svg viewBox="0 0 24 24" aria-hidden="true"><rect x="3" y="5" width="18" height="14" rx="2"/><path d="M8 9h8M8 13h5"/></svg>' },
        { label: 'Pengaturan Lokasi', active: false, icon: '<svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 2v20M2 12h20M5.5 5.5l13 13M18.5 5.5l-13 13"/></svg>' },
        { label: 'Sistem Admin', active: false, icon: '<svg viewBox="0 0 24 24" aria-hidden="true"><path d="M20 7h-8l-2-3H4a2 2 0 0 0-2 2v12a2 2 0 0 0 2 2h16a2 2 0 0 0 2-2V9a2 2 0 0 0-2-2z"/></svg>' },
        { label: 'Keluar', active: false, icon: '<svg viewBox="0 0 24 24" aria-hidden="true"><path d="M10 17l5-5-5-5M15 12H3M13 3h7v18h-7"/></svg>' }
      ],
      statCards: [
        { label: 'Kedatangan', value: '2.500', change: '30% dari minggu lalu', direction: 'up', tone: 'mint', icon: 'curve' },
        { label: 'Pop Lama', value: '2.000', change: '20% dari minggu lalu', direction: 'down', tone: 'pink', icon: 'curve' },
        { label: 'Pop Baru', value: '500', change: '15% dari minggu lalu', direction: 'up', tone: 'blue', icon: 'square' },
        { label: 'Keluar', value: '1.500', change: '30% dari minggu lalu', direction: 'down', tone: 'coral', icon: 'line' }
      ]
    }
  }
}
</script>

<style scoped>
.dashboard-page {
  min-height: 100vh;
  background: #0d141d;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 26px 14px;
}

.dashboard-shell {
  width: min(1260px, 100%);
  min-height: 760px;
  background: #eef2f4;
  border-radius: 18px;
  overflow: hidden;
  display: grid;
  grid-template-columns: 250px 1fr;
  box-shadow: 0 24px 55px rgba(0, 0, 0, 0.22);
}

.sidebar {
  background: #1b232b;
  color: rgba(255, 255, 255, 0.9);
  padding: 18px 12px 18px 16px;
}

.brand {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 8px 10px 18px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.08);
}

.brand-mark {
  width: 34px;
  height: 34px;
  border-radius: 9px;
  background: linear-gradient(135deg, #f4d7a9, #d9a363);
  color: #1d2730;
  display: grid;
  place-items: center;
  font-weight: 800;
  font-size: 1.1rem;
}

.brand-copy h2 {
  font-size: 0.96rem;
  font-weight: 700;
  line-height: 1.2;
  color: #f5f5f3;
}

.brand-copy small {
  display: block;
  margin-top: 2px;
  opacity: 0.75;
  font-size: 0.68rem;
}

.menu {
  margin-top: 18px;
}

.menu-section {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.menu-item {
  display: flex;
  align-items: center;
  gap: 10px;
  border-radius: 10px;
  padding: 10px 12px;
  color: rgba(255, 255, 255, 0.7);
  font-size: 0.76rem;
  transition: 0.2s ease;
}

.menu-item.active {
  background: rgba(255, 255, 255, 0.06);
  color: #fff;
}

.menu-item:hover {
  background: rgba(255, 255, 255, 0.05);
}

.menu-icon {
  width: 18px;
  height: 18px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  opacity: 0.9;
}

.menu-icon svg {
  width: 16px;
  height: 16px;
  stroke: currentColor;
  fill: none;
  stroke-width: 1.8;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.main-panel {
  background: #eef2f4;
  padding: 16px 18px 20px;
}

.topbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: rgba(255, 255, 255, 0.12);
  border: 1px solid rgba(17, 24, 39, 0.06);
  border-radius: 10px;
  padding: 12px 12px 10px;
}

.topbar-left,
.topbar-right {
  display: flex;
  align-items: center;
  gap: 12px;
}

.toggle-btn {
  width: 26px;
  height: 26px;
  border: 1px solid rgba(17, 24, 39, 0.08);
  background: rgba(255, 255, 255, 0.5);
  border-radius: 8px;
  display: grid;
  place-items: center;
  cursor: pointer;
}

.toggle-btn svg {
  width: 14px;
  height: 14px;
  stroke: #101828;
  stroke-width: 2;
  fill: none;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.topbar-label {
  font-size: 0.8rem;
  color: #475467;
}

.locale-btn {
  border: 1px solid rgba(17, 24, 39, 0.1);
  background: rgba(255, 255, 255, 0.5);
  color: #344054;
  padding: 8px 10px;
  border-radius: 8px;
  font-size: 0.72rem;
  cursor: pointer;
}

.profile-box {
  display: flex;
  align-items: center;
  gap: 10px;
  background: rgba(255, 255, 255, 0.35);
  border: 1px solid rgba(17, 24, 39, 0.07);
  border-radius: 12px;
  padding: 6px 10px;
}

.avatar {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  background: linear-gradient(135deg, #f7d9b0, #d4a25d);
  color: #1f2937;
  display: grid;
  place-items: center;
  font-weight: 700;
  font-size: 0.75rem;
}

.profile-meta {
  display: flex;
  flex-direction: column;
  line-height: 1.15;
}

.profile-meta strong {
  font-size: 0.8rem;
  color: #17212c;
}

.profile-meta small {
  font-size: 0.62rem;
  color: #6b7280;
}

.content-panel {
  padding-top: 20px;
}

.content-panel h1 {
  font-size: clamp(1.8rem, 2vw, 2.4rem);
  font-weight: 700;
  color: #111827;
  margin: 8px 0 18px;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 18px;
  margin-top: 10px;
}

.stat-card {
  border-radius: 18px;
  padding: 16px 18px 14px;
  min-height: 140px;
  background: #f8f9fb;
  border: 1px solid rgba(15, 23, 42, 0.06);
  box-shadow: 0 8px 18px rgba(15, 23, 42, 0.03);
}

.stat-card.mint {
  background: linear-gradient(180deg, #f5fefb 0%, #f0f8f6 100%);
}

.stat-card.pink {
  background: linear-gradient(180deg, #fff6fb 0%, #fdf0f5 100%);
}

.stat-card.blue {
  background: linear-gradient(180deg, #f0f9ff 0%, #eef8ff 100%);
}

.stat-card.coral {
  background: linear-gradient(180deg, #fff4f2 0%, #feefec 100%);
}

.stat-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  color: #6b7280;
  font-size: 0.78rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.08em;
}

.stat-icon-wrap {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  display: grid;
  place-items: center;
  border: 2px solid rgba(22, 163, 74, 0.18);
  background: rgba(255, 255, 255, 0.7);
}

.mint .stat-icon-wrap {
  border-color: rgba(22, 163, 74, 0.2);
}

.pink .stat-icon-wrap {
  border-color: rgba(236, 72, 153, 0.2);
}

.blue .stat-icon-wrap {
  border-color: rgba(59, 130, 246, 0.2);
}

.coral .stat-icon-wrap {
  border-color: rgba(251, 146, 60, 0.2);
}

.stat-icon-wrap svg {
  width: 20px;
  height: 20px;
  fill: none;
  stroke: currentColor;
  stroke-width: 1.8;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.stat-card.mint .stat-icon-wrap {
  color: #1ea97d;
}

.stat-card.pink .stat-icon-wrap {
  color: #d946ef;
}

.stat-card.blue .stat-icon-wrap {
  color: #3b82f6;
}

.stat-card.coral .stat-icon-wrap {
  color: #f97316;
}

.stat-body {
  display: flex;
  align-items: end;
  justify-content: space-between;
  margin-top: 18px;
}

.stat-value {
  font-size: clamp(1.9rem, 2vw, 2.5rem);
  font-weight: 800;
  color: #1f2937;
  letter-spacing: -0.05em;
}

.stat-trend {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font-size: 0.7rem;
  color: #4b5563;
  margin-bottom: 8px;
  white-space: nowrap;
}

.trend-arrow {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  font-weight: 700;
  font-size: 0.9rem;
}

.mint .trend-arrow {
  background: rgba(16, 185, 129, 0.1);
  color: #0f9d78;
}

.pink .trend-arrow {
  background: rgba(244, 114, 182, 0.1);
  color: #db2777;
}

.blue .trend-arrow {
  background: rgba(96, 165, 250, 0.1);
  color: #2563eb;
}

.coral .trend-arrow {
  background: rgba(251, 146, 60, 0.1);
  color: #ea580c;
}

@media (max-width: 980px) {
  .dashboard-shell {
    grid-template-columns: 1fr;
  }

  .sidebar {
    padding-bottom: 10px;
  }

  .stats-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 640px) {
  .dashboard-page {
    padding: 18px 12px;
  }

  .topbar {
    flex-direction: column;
    align-items: flex-start;
    gap: 12px;
  }

  .topbar-right {
    width: 100%;
    justify-content: space-between;
  }

  .stats-grid {
    grid-template-columns: 1fr;
  }
}
</style>
