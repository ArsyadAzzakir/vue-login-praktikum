<template>
  <!-- Menghapus semua class styling dari card -->
  <div>
    <!-- Menghapus class styling dan menggunakan tag h2 sederhana -->
    <h2>Login</h2>
    <form @submit.prevent="handleLogin">
      
      <!-- Hapus DIV: Sekarang label dan input akan berada pada satu baris -->
      
      <!-- Baris Username -->
      <label for="username">Username:</label>
      <input type="text" id="username" v-model="username" required />
      <br><br> <!-- Jeda baris tambahan untuk baris Password -->

      <!-- Baris Password -->
      <label for="password">Password:</label>
      <input type="password" id="password" v-model="password" required />
      <br><br> <!-- Jeda baris tambahan untuk tombol Login -->

      <button type="submit">Login</button>
      
      <!-- Pesan Error hanya akan menggunakan styling default browser (merah) -->
      <!-- Jika gagal, pesan ini akan muncul -->
      <p v-if="errorMessage" style="color: red;">{{ errorMessage }}</p>
    </form>
  </div>
</template>

<script>
export default {
  name: 'UserLogin',
  // Memastikan komponen ini memancarkan event
  emits: ['loginSuccess'], 
  data() {
    return {
      username: '',
      password: '',
      errorMessage: ''
    };
  },
  methods: {
    handleLogin() {
      // Logika validasi login
      if (this.username === 'admin' && this.password === 'admin') {
        this.errorMessage = ''; 
        this.$emit('loginSuccess'); // Emit the event if login is successful
      } else {
        this.errorMessage = 'Invalid username or password'; // Pesan tanpa titik
      }
    }
  }
};
</script>

<style scoped>
/* HAPUS SEMUA STYLE CSS DI SINI UNTUK MENDAPATKAN TAMPILAN DEFAULT BROWSER */
/* Hapus margin-bottom di sini karena sudah menggunakan <br> */
</style>
