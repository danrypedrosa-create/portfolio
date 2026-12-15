<template>
<header class="shell-header">
  <div class="shell-header-inner">
    <RouterLink to="/" class="brand" aria-label="Danry Pedrosa home"><span class="brand-icon" aria-hidden="true">&gt;_</span><span>danry<span class="accent">.sec</span><small>SECURITY OPERATIONS / PORTFOLIO</small></span></RouterLink>
    <nav aria-label="Main navigation" :class="{expanded: menu}"><RouterLink v-for="link in links" :key="link.to" :to="link.to" :class="{active: $route.path === link.to}" @click="menu = false"><span class="nav-index">{{link.index}}</span>{{link.name}}</RouterLink></nav>
    <button class="menu-toggle" type="button" :aria-expanded="menu" aria-label="Toggle navigation" @click="menu=!menu">{{ menu ? 'CLOSE ×' : 'MENU ☰' }}</button>
    <a class="header-cta" href="mailto:danrypedrosa@gmail.com">CONNECT ↗</a>
  </div>
</header>
</template>
<script setup lang="ts">
import {ref} from 'vue'
import {RouterLink} from 'vue-router'
const menu=ref(false)
const links=[{to:'/',name:'Overview',index:'01'},{to:'/experience',name:'Experience',index:'02'},{to:'/certifications',name:'Credentials',index:'03'},{to:'/contact',name:'Contact',index:'04'}]
</script>