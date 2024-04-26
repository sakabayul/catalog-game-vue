<template>
  <el-menu
    :default-active="activeIndex"
    class="el-menu-demo"
    mode="horizontal"
    :ellipsis="false"
    @select="handleSelect"
  >
    <router-link to="/">
      <el-menu-item index="0">
        <img style="width: 150px" src="/assets/image/Logo.png" alt="Valorant" />
      </el-menu-item>
    </router-link>
    <div class="flex-grow" />
    <el-sub-menu index="1">
      <template #title><p>Menu</p></template>
      <el-menu-item index="1-1">Forum</el-menu-item>
      <el-menu-item index="1-2">Esports</el-menu-item>
      <el-menu-item index="1-3">Promotions</el-menu-item>
      <el-sub-menu index="1-4">
        <template #title>Blog</template>
        <el-menu-item index="1-4-1">Event</el-menu-item>
        <el-menu-item index="1-4-2">News</el-menu-item>
        <el-menu-item index="1-4-3">Esports</el-menu-item>
      </el-sub-menu>
      <el-menu-item index="1-5">Top Player</el-menu-item>
      <el-menu-item index="1-6">Game Guide</el-menu-item>
      <el-menu-item index="1-7">Sportsbook</el-menu-item>
      <el-menu-item index="1-8">SponsorShips</el-menu-item>
      <el-menu-item index="1-9">Help Center</el-menu-item>
    </el-sub-menu>
  </el-menu>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const activeIndex = ref('1')
const handleSelect = (key, keyPath) => {
  console.log(key, keyPath)
}
</script>

<style scoped>
.flex-grow {
  flex-grow: 1;
}
</style>
