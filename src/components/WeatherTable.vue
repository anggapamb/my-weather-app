<template>
  <section>
    <div class="controls">
      <button @click="fetchData" :disabled="loading">Refresh</button>
      <span v-if="loading">Memuat...</span>
      <span v-if="error" class="error">Error: {{ error }}</span>
    </div>

    <table v-if="rows.length" class="weather-table">
      <thead>
        <tr>
          <th>No</th>
          <th>Waktu (ISO)</th>
          <th>Suhu (°C)</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(r, idx) in rows" :key="r.time">
          <td>{{ idx + 1 }}</td>
          <td>{{ r.time }}</td>
          <td>{{ r.temperature_2m }}</td>
        </tr>
      </tbody>
    </table>

    <p v-else class="muted">Tidak ada data. Klik Refresh.</p>
  </section>
</template>

<script>
export default {
  name: 'WeatherTable',
  data() {
    return {
      rows: [],
      loading: false,
      error: null
    }
  },
  mounted() {
    this.fetchData()
  },
  methods: {
    async fetchData() {
      this.loading = true
      this.error = null
      try {
        
        const url = 'https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m'
        const res = await fetch(url)
        if (!res.ok) throw new Error(`HTTP ${res.status}`)
        const json = await res.json()

        const times = json?.hourly?.time || []
        const temps = json?.hourly?.temperature_2m || []

        const rows = times.map((t, i) => ({
          time: t,
          temperature_2m: (temps[i] !== undefined) ? temps[i] : null
        }))

        this.rows = rows.slice(0, 200)
      } catch (err) {
        console.error(err)
        this.error = err.message || String(err)
      } finally {
        this.loading = false
      }
    }
  }
}
</script>

<style scoped>
.controls { display:flex; gap:0.75rem; align-items:center; margin-bottom:0.75rem; }
.error { color: #b00020; }

.weather-table { width:100%; border-collapse: collapse; }
.weather-table th, .weather-table td {
  border: 1px solid #ddd;
  padding: 0.5rem 0.75rem;
  text-align: left;
}
.weather-table thead { background:#f3f4f6; }
.weather-table tbody tr:nth-child(even) { background:#fafafa; }
</style>
