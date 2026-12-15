<template>
  <div class="site-shell min-h-screen text-slate-100">
    <Header />

    <main class="site-main relative mx-auto max-w-7xl px-5 py-8 sm:px-8 lg:px-12">
      <transition name="fade" mode="out-in">
        <router-view />
      </transition>
    </main>

    <Footer />
  </div>
</template>

<script setup>
import Header from './components/Header.vue'
import Footer from './components/Footer.vue'
</script>