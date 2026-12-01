<script setup>
import { ref } from 'vue'

const activeMenu = ref('Dashboard')

const menus = [
  { name: 'Dashboard', icon: '▦' },
  { name: 'Products', icon: '🌱' },
  { name: 'Categories', icon: '▤' },
  { name: 'Orders', icon: '🛒' },
  { name: 'Customers', icon: '👥' },
  { name: 'Sales', icon: '📈' },
  { name: 'Settings', icon: '⚙' }
]

const stats = [
  { title: 'Total Products', value: '248', icon: '🌱', change: '+12.5%' },
  { title: 'Total Orders', value: '1,284', icon: '🛒', change: '+8.2%' },
  { title: 'Total Customers', value: '856', icon: '👥', change: '+5.4%' },
  { title: 'Total Revenue', value: '$12,450', icon: '💰', change: '+15.8%' }
]

const orders = [
  { id: '#ORD001', customer: 'Sokha', product: 'Tomato Seeds', price: '$25', status: 'Completed' },
  { id: '#ORD002', customer: 'Dara', product: 'Sunflower Seeds', price: '$18', status: 'Pending' },
  { id: '#ORD003', customer: 'Sreynich', product: 'Chili Seeds', price: '$32', status: 'Completed' },
  { id: '#ORD004', customer: 'Vanna', product: 'Lettuce Seeds', price: '$15', status: 'Processing' }
]

const sales = [
  { month: 'Jan', height: 45 },
  { month: 'Feb', height: 65 },
  { month: 'Mar', height: 50 },
  { month: 'Apr', height: 80 },
  { month: 'May', height: 60 },
  { month: 'Jun', height: 95 },
  { month: 'Jul', height: 75 },
  { month: 'Aug', height: 100 },
  { month: 'Sep', height: 70 },
  { month: 'Oct', height: 85 },
  { month: 'Nov', height: 65 },
  { month: 'Dec', height: 90 }
]
</script>

<template>
  <div class="dashboard">

    <!-- Sidebar -->
    <aside class="sidebar">
      <div class="logo">
        🌿 <span>GreenLeaf</span>
      </div>

      <p class="menu-title">MAIN MENU</p>

      <nav>
        <button
          v-for="menu in menus"
          :key="menu.name"
          :class="{ active: activeMenu === menu.name }"
          @click="activeMenu = menu.name"
          class="menu-item"
        >
          <span>{{ menu.icon }}</span>
          {{ menu.name }}
        </button>
      </nav>

      <div class="sidebar-bottom">
        <div class="profile">
          <div class="avatar">A</div>
          <div>
            <strong>admin</strong>
            <small>Administrator</small>
          </div>
        </div>
      </div>
    </aside>

    <!-- Main Content -->
    <main class="main-content">

      <!-- Header -->
      <header class="topbar">
        <div>
          <h2>Product Management</h2>
          <p>Welcome back! Here's your shop overview.</p>
        </div>
        <div class="top-actions">
          <span class="notification">🔔</span>
          <span class="admin-name">Admin</span>
        </div>
      </header>

      <!-- Statistics -->
      <section class="stats-grid">
        <div class="stat-card" v-for="stat in stats" :key="stat.title">
          <div class="stat-top">
            <span>{{ stat.title }}</span>
            <span class="stat-icon">{{ stat.icon }}</span>
          </div>
          <h2>{{ stat.value }}</h2>
          <small class="growth">{{ stat.change }} from last month</small>
        </div>
      </section>

      <!-- Charts -->
      <section class="charts-grid">

        <div class="panel sales-panel">
          <div class="panel-heading">
            <div>
              <h3>Sales Overview</h3>
              <p>Monthly sales performance</p>
            </div>
            <span class="year">2026 ▾</span>
          </div>

          <div class="chart">
            <div class="y-labels">
              <span>$5,000</span>
              <span>$4,000</span>
              <span>$3,000</span>
              <span>$2,000</span>
              <span>$1,000</span>
            </div>

            <div class="bars">
              <div class="bar-item" v-for="item in sales" :key="item.month">
                <div
                  class="bar"
                  :style="{ height: item.height + '%' }"
                ></div>
                <small>{{ item.month }}</small>
              </div>
            </div>
          </div>
        </div>
  <div class="panel">
          <h3>Order Status</h3>
          <p>Current order summary</p>

          <div class="status-list">
            <div><span class="dot green"></span> Completed <strong>65%</strong></div>
            <div><span class="dot orange"></span> Pending <strong>20%</strong></div>
            <div><span class="dot blue"></span> Processing <strong>15%</strong></div>
          </div>

          <div class="donut">
            <span>1,284<br/><small>Orders</small></span>
          </div>
        </div>
      </section>

      <!-- Recent Orders -->
      <section class="panel orders-panel">
        <div class="panel-heading">
          <div>
            <h3>Recent Orders</h3>
            <p>Latest customer purchases</p>
          </div>
          <button class="view-btn">View All</button>
        </div>

        <div class="table-wrapper">
          <table>
            <thead>
              <tr>
                <th>Order ID</th>
                <th>Customer</th>
                <th>Product</th>
                <th>Price</th>
                <th>Status</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="order in orders" :key="order.id">
                <td>{{ order.id }}</td>
                <td>{{ order.customer }}</td>
                <td>{{ order.product }}</td>
                <td>{{ order.price }}</td>
                <td>
                  <span class="status" :class="order.status.toLowerCase()">
                    {{ order.status }}
                  </span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </section>

    </main>
  </div>
</template>
