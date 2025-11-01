<template>
  <div id="app">
    <!-- Menampilkan UserLogin jika pengguna belum login -->
    <UserLogin v-if="!isLoggedIn" @loginSuccess="isLoggedIn = true" />
    <!-- Menampilkan UserDashboard jika pengguna sudah login -->
    <UserDashboard v-else @logout="isLoggedIn = false" />
  </div>
</template>

<script>
// SOAL: Definisikan variabel import
import UserLogin from './components/UserLogin.vue';
import UserDashboard from './components/UserDashboard.vue';

export default {
  name: 'App',
  components: {
    // SOAL: panggil components yang akan digunakan
    UserLogin,
    UserDashboard,
  },
  data() {
    return {
      // Status login awal
      isLoggedIn: false
    };
  }
};
</script>

<style>
/* HAPUS SEMUA STYLING GLOBAL AGAR KOMPONEN ANAK (UserLogin/Dashboard) MENGGUNAKAN TAMPILAN DEFAULT BROWSER */
/* Hanya menyisakan body default */
body {
  margin: 0;
  padding: 0;
  /* Hapus semua styling layout seperti flexbox, background, dll. */
}

#app {
  /* Hapus semua styling card, shadow, dan centering */
}
</style>
