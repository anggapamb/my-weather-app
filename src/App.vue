<template>
  <div class="app">
    <header>
      <h1>Prakiraan Cuaca di Jakarta</h1>
      <p class="muted">Nama : Angga Pambudi Setiawan</p>
      <p class="muted">NIM : 050471963</p>
      <p class="muted">Prodi : Sistem Informasi</p>
      <p class="muted">UPBJJ : Semarang</p>
    </header>

    <main>
      <WeatherTable/>
    </main>

  </div>
</template>

<script>
import WeatherTable from './components/WeatherTable.vue'

export default {
  name: 'App',
  components: { WeatherTable }
}
</script>

<style scoped>
.app { max-width: 900px; margin: 2rem auto; padding: 1rem; font-family: system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial; }
header h1 { margin: 0 0 0.25rem 0; font-size: 1.6rem; }
.muted { color:#666; font-size:0.9rem; }
footer { margin-top: 1.5rem; text-align:center; font-size:0.9rem; }
</style>