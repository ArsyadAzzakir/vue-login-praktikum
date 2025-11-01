<template>
  <!-- Hapus class dashboard-card -->
  <div>
    <!-- Judul besar -->
    <h2>Welcome to the Dashboard</h2>
    <!-- Paragraf sederhana -->
    <p>You are logged in.</p>
    
    <!-- Tombol Logout polos tanpa class -->
    <button @click="logout">
      Logout
    </button>
  </div>
</template>

<script>
export default {
  name: 'UserDashboard',
  // Pastikan komponen ini memancarkan event
  emits: ['logout'],
  methods: {
    // Method ini memancarkan event 'logout' ke parent component (App.vue)
    logout() {
      this.$emit('logout');
    }
  }
};
</script>

<style scoped>
/* HAPUS SEMUA STYLE CSS DI SINI AGAR TAMPILAN MENJADI DEFAULT BROWSER */
</style>
