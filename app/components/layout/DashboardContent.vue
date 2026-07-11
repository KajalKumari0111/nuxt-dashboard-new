<script setup>
import {
  Users,
  Clock3,
  DollarSign,
  ShoppingCart
} from "lucide-vue-next"
import VueApexCharts from "vue3-apexcharts"

const cards = [
  {
    title: "CUSTOMERS",
    value: "876",
    change: "+6%",
    positive: true,
    icon: Users,
  },
  {
    title: "CONVERSIONS",
    value: "1499",
    change: "+16%",
    positive: true,
    icon: Clock3,
  },
  {
    title: "REVENUE",
    value: "$442,980",
    change: "+13%",
    positive: true,
    icon: DollarSign,
  },
  {
    title: "ORDERS",
    value: "129",
    change: "-5%",
    positive: false,
    icon: ShoppingCart,
  },
]
const chartSeries = [
  {
    name: "Revenue",
    data: [
      6200,
      5000,
      4300,
      1961,
      4200,
      3200,
      3900,
      2100,
      2709,
      2500,
      8295,
      6100,
      2400,
      5200
    ]
  }
]

const chartOptions = {
  chart: {
    type: "area",
    toolbar: {
      show: false
    },
    zoom: {
      enabled: false
    },
    background: "transparent",
    offsetY: -25
  },
  stroke: {
    curve: "smooth",
    width: 3
  },
  fill: {
    opacity: 0.35
  },
  colors: ["#22c55e"],
grid: {
  show: true,
  borderColor: "#374151",
  strokeDashArray: 0,
  position: "back",

  padding: {
    top: -2,
    right: 0,
    bottom: -5,
    left: 0
  },

  xaxis: {
    lines: {
      show: true
    }
  },

  yaxis: {
    lines: {
      show: false
    }
  }
},
  xaxis: {
    categories: [
      "24 Jun",
      "25 Jun",
      "26 Jun",
      "27 Jun",
      "28 Jun",
      "29 Jun",
      "30 Jun",
      "1 Jul",
      "2 Jul",
      "3 Jul",
      "4 Jul",
      "5 Jul",
      "6 Jul",
      "7 Jul"
    ],
    labels: {
      style: {
        colors: "#94a3b8"
      }
    }
  },
yaxis: {
  min: 0,
  max: 10000,
  tickAmount: 5,

  labels: {
    show: false
  },

  axisBorder: {
    show: false
  },

  axisTicks: {
    show: false
  }
},
  dataLabels: {
    enabled: false
  },
  tooltip: {
  theme: "dark",
  y: {
    formatter: (value) => `$${value.toLocaleString()}`
  }
},
  theme: {
    mode: "dark"
  }
}
</script>

<template>
  <main class="flex-1 overflow-y-auto bg-[#111827] p-6">

    <!-- Top Stats -->
    <div
      class="grid grid-cols-4 overflow-hidden rounded-xl border border-slate-700 bg-[#1a1b23]"
    >
      <div
        v-for="(card,index) in cards"
        :key="card.title"
        class="px-5 py-4"
        :class="index !== 3 ? 'border-r border-slate-700' : ''"
      >
        <div
          class="mb-4 flex h-9 w-9 items-center justify-center rounded-full bg-green-500/10 border border-green-500/40"
        >
          <component
            :is="card.icon"
            class="h-5 w-5 text-green-400"
          />
        </div>

      

        <p class="text-xs font-semibold text-slate-300">
          {{ card.title }}
        </p>

        <div class="mt-3 flex items-center gap-3">
          <h2 class="text-2xl font-bold text-white">
            {{ card.value }}
          </h2>

          <span
            class="rounded-md px-2 py-1 text-xs font-semibold"
            :class="
              card.positive
                ? 'bg-green-500/20 text-green-400'
                : 'bg-red-500/20 text-red-400'
            "
          >
            {{ card.change }}
          </span>
        </div>
      </div>
    </div>

    <!-- Revenue Card -->
    <div
      class="mt-6 rounded-xl border border-slate-700 bg-[#1a1b23] pt-6 pb-4"
    >
      <p class="text-sm font-semibold text-slate-400">
        REVENUE
      </p>

      <h2 class="mt-2 text-3xl font-bold text-white">
        $69,549
      </h2>

      <div class="mt-6 h-[420px]">

  <!-- Chart Area -->
  <div class="relative h-[320px]">

    
    <!-- Placeholder -->
     <div class="absolute top-0 left-0 w-full border-t border-slate-700"></div>
  <VueApexCharts
  type="area"
  height="400"
  :options="chartOptions"
  :series="chartSeries"
/>

  </div>

</div>
    </div>
    <div class="mt-6 rounded-xl border border-slate-700 bg-[#1a1b23] overflow-hidden">
  <table class="w-full text-sm text-slate-300">
    <thead class="bg-slate-700/30 border-b border-slate-700">
      <tr>
        <th class="px-6 py-4 text-left">ID</th>
        <th class="px-6 py-4 text-left">Date</th>
        <th class="px-6 py-4 text-left">Status</th>
        <th class="px-6 py-4 text-left">Email</th>
        <th class="px-6 py-4 text-right">Amount</th>
      </tr>
    </thead>

    <tbody>
      <tr class="border-b border-slate-700">
        <td class="px-6 py-4">#4596</td>
        <td class="px-6 py-4">Jul 6, 11:18</td>
        <td class="px-6 py-4">
          <span class="rounded-md bg-red-500/20 px-2 py-1 text-red-400">Failed</span>
        </td>
        <td class="px-6 py-4">william.brown@example.com</td>
        <td class="px-6 py-4 text-right">€387.00</td>
      </tr>

      <tr class="border-b border-slate-700">
        <td class="px-6 py-4">#4600</td>
        <td class="px-6 py-4">Jul 6, 01:18</td>
        <td class="px-6 py-4">
          <span class="rounded-md bg-slate-500/20 px-2 py-1 text-slate-300">Refunded</span>
        </td>
        <td class="px-6 py-4">james.anderson@example.com</td>
        <td class="px-6 py-4 text-right">€128.00</td>
      </tr>

      <tr class="border-b border-slate-700">
        <td class="px-6 py-4">#4597</td>
        <td class="px-6 py-4">Jul 6, 00:18</td>
        <td class="px-6 py-4">
          <span class="rounded-md bg-slate-500/20 px-2 py-1 text-slate-300">Refunded</span>
        </td>
        <td class="px-6 py-4">william.brown@example.com</td>
        <td class="px-6 py-4 text-right">€193.00</td>
      </tr>

      <tr class="border-b border-slate-700">
        <td class="px-6 py-4">#4599</td>
        <td class="px-6 py-4">Jul 5, 22:18</td>
        <td class="px-6 py-4">
          <span class="rounded-md bg-red-500/20 px-2 py-1 text-red-400">Failed</span>
        </td>
        <td class="px-6 py-4">ethan.harris@example.com</td>
        <td class="px-6 py-4 text-right">€622.00</td>
      </tr>

      <tr>
        <td class="px-6 py-4">#4598</td>
        <td class="px-6 py-4">Jul 5, 19:18</td>
        <td class="px-6 py-4">
          <span class="rounded-md bg-slate-500/20 px-2 py-1 text-slate-300">Refunded</span>
        </td>
        <td class="px-6 py-4">james.anderson@example.com</td>
        <td class="px-6 py-4 text-right">€369.00</td>
      </tr>
    </tbody>
  </table>
</div>

  </main>
</template>