<script setup>
import { useDashboardStore } from '@/stores/dashboard'
import { useTicketStore } from '@/stores/ticket'
import { Chart } from 'chart.js/auto'
import feather from 'feather-icons'
import { DateTime } from 'luxon'
import { storeToRefs } from 'pinia'
import { computed, nextTick, onBeforeUnmount, onMounted, ref, watch } from 'vue'

/* ================= STORE ================= */
const dashboardStore = useDashboardStore()
const { statistic } = storeToRefs(dashboardStore)
const { fetchStatistics } = dashboardStore

const ticketStore = useTicketStore()
const { tickets } = storeToRefs(ticketStore)
const { fetchTickets } = ticketStore

/* ================= HELPER ================= */
const percentageChange = (current, previous) => {
  if (!previous || previous === 0) return 0
  return Math.round(((current - previous) / previous) * 100)
}

/* ================= COMPUTED ================= */
const totalTicketChange = computed(() =>
  statistic.value
    ? percentageChange(
        statistic.value.total_tickets,
        statistic.value.total_tickets_last_month
      )
    : 0
)

const activeTicketChange = computed(() =>
  statistic.value
    ? percentageChange(
        statistic.value.active_tickets,
        statistic.value.active_tickets_last_month
      )
    : 0
)

const resolvedTicketChange = computed(() =>
  statistic.value
    ? percentageChange(
        statistic.value.resolved_tickets,
        statistic.value.resolved_tickets_last_month
      )
    : 0
)

const avgTimeChange = computed(() =>
  statistic.value
    ? percentageChange(
        statistic.value.avg_resolution_time,
        statistic.value.avg_resolution_time_last_month
      )
    : 0
)

/* ================= CHART ================= */
const chartRef = ref(null)
let chartInstance = null

const renderChart = () => {
  if (!chartRef.value || !statistic.value) return

  if (chartInstance) {
    chartInstance.destroy()
  }

  chartInstance = new Chart(chartRef.value, {
    type: 'doughnut',
    data: {
      labels: ['Open', 'On Progress', 'Resolved', 'Rejected'],
      datasets: [
        {
          data: [
            statistic.value.status_distribution?.open ?? 0,
            statistic.value.status_distribution?.onprogress ?? 0,
            statistic.value.status_distribution?.resolved ?? 0,
            statistic.value.status_distribution?.rejected ?? 0
          ],
          backgroundColor: ['#3B82F6', '#FBBF24', '#10B981', '#EF4444']
        }
      ]
    },
    options: {
      plugins: {
        legend: { position: 'bottom' }
      },
      cutout: '70%'
    }
  })
}

/* ================= WATCH ================= */
watch(statistic, async () => {
  await nextTick()
  renderChart()
  feather.replace()
})

/* ================= MOUNTED ================= */
onMounted(async () => {
  await Promise.all([
    fetchStatistics(),
    fetchTickets()
  ])

  await nextTick()
  renderChart()
  feather.replace()
})

/* ================= CLEANUP ================= */
onBeforeUnmount(() => {
  if (chartInstance) {
    chartInstance.destroy()
  }
})
</script>

<template>
  <!-- ================= STAT CARDS ================= -->
  <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">

    <!-- TOTAL TIKET -->
    <div class="bg-white p-6 rounded-xl shadow-sm border">
      <div class="flex justify-between">
        <div>
          <p class="text-sm text-gray-600">Total Tiket</p>
          <h3 class="text-2xl font-bold">{{ statistic?.total_tickets ?? 0 }}</h3>
        </div>
        <div class="p-3 bg-blue-50 rounded-lg">
          <i data-feather="tag" class="w-6 h-6 text-blue-600"></i>
        </div>
      </div>

      <div class="mt-4 flex items-center text-sm">
        <span
          class="flex items-center"
          :class="totalTicketChange >= 0 ? 'text-green-500' : 'text-red-500'"
        >
          <i
            :data-feather="totalTicketChange >= 0 ? 'trending-up' : 'trending-down'"
            class="w-4 h-4 mr-1"
          ></i>
          {{ Math.abs(totalTicketChange) }}%
        </span>
        <span class="ml-2 text-gray-500">vs bulan lalu</span>
      </div>
    </div>

    <!-- TIKET AKTIF -->
    <div class="bg-white p-6 rounded-xl shadow-sm border">
      <div class="flex justify-between">
        <div>
          <p class="text-sm text-gray-600">Tiket Aktif</p>
          <h3 class="text-2xl font-bold">{{ statistic?.active_tickets ?? 0 }}</h3>
        </div>
        <div class="p-3 bg-yellow-50 rounded-lg">
          <i data-feather="clock" class="w-6 h-6 text-yellow-600"></i>
        </div>
      </div>

      <div class="mt-4 flex items-center text-sm">
        <span
          class="flex items-center"
          :class="activeTicketChange >= 0 ? 'text-green-500' : 'text-red-500'"
        >
          <i
            :data-feather="activeTicketChange >= 0 ? 'trending-up' : 'trending-down'"
            class="w-4 h-4 mr-1"
          ></i>
          {{ Math.abs(activeTicketChange) }}%
        </span>
        <span class="ml-2 text-gray-500">vs bulan lalu</span>
      </div>
    </div>

    <!-- SELESAI -->
    <div class="bg-white p-6 rounded-xl shadow-sm border">
      <div class="flex justify-between">
        <div>
          <p class="text-sm text-gray-600">Selesai</p>
          <h3 class="text-2xl font-bold">{{ statistic?.resolved_tickets ?? 0 }}</h3>
        </div>
        <div class="p-3 bg-green-50 rounded-lg">
          <i data-feather="check-circle" class="w-6 h-6 text-green-600"></i>
        </div>
      </div>

      <div class="mt-4 flex items-center text-sm">
        <span
          class="flex items-center"
          :class="resolvedTicketChange >= 0 ? 'text-green-500' : 'text-red-500'"
        >
          <i
            :data-feather="resolvedTicketChange >= 0 ? 'trending-up' : 'trending-down'"
            class="w-4 h-4 mr-1"
          ></i>
          {{ Math.abs(resolvedTicketChange) }}%
        </span>
        <span class="ml-2 text-gray-500">vs bulan lalu</span>
      </div>
    </div>

    <!-- AVG TIME -->
    <div class="bg-white p-6 rounded-xl shadow-sm border">
      <div class="flex justify-between">
        <div>
          <p class="text-sm text-gray-600">Rata-rata Waktu</p>
          <h3 class="text-2xl font-bold">
            {{ statistic?.avg_resolution_time ?? 0 }} Jam
          </h3>
        </div>
        <div class="p-3 bg-purple-50 rounded-lg">
          <i data-feather="clock" class="w-6 h-6 text-purple-600"></i>
        </div>
      </div>

      <div class="mt-4 flex items-center text-sm">
        <span
          class="flex items-center"
          :class="avgTimeChange <= 0 ? 'text-green-500' : 'text-red-500'"
        >
          <i
            :data-feather="avgTimeChange <= 0 ? 'trending-down' : 'trending-up'"
            class="w-4 h-4 mr-1"
          ></i>
          {{ Math.abs(avgTimeChange) }}%
        </span>
        <span class="ml-2 text-gray-500">vs bulan lalu</span>
      </div>
    </div>
  </div>

  <div class="grid grid-cols-12 gap-6 mt-6">
    <div class="col-span-8 bg-white rounded-xl shadow-sm border">
      <div class="p-6 border-b">
        <h3 class="font-semibold">Tiket Terbaru</h3>
      </div>

      <div v-for="ticket in tickets" :key="ticket.code" class="p-4 border-b">
        <h4 class="font-medium">{{ ticket.title }}</h4>
        <p class="text-xs text-gray-500">#{{ ticket.code }}</p>
        <span class="text-xs text-gray-400">
          {{ DateTime.fromISO(ticket.created_at).toRelative() }}
        </span>
      </div>
    </div>

    <div class="col-span-4 bg-white rounded-xl shadow-sm p-6 border">
      <h3 class="font-semibold mb-4">Distribusi Status</h3>
      <canvas ref="chartRef"></canvas>
    </div>
  </div>
</template>