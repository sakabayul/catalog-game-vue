<script setup>
import NavigationAside from '@/components/navigations/NavigationAside.vue'
import MainCatalog from '@/components/MainCatalog.vue'
</script>

<template>
  <div class="container">
    <aside class="navigation desktop">
      <NavigationAside />
    </aside>
    <main class="main-content">
      <MainCatalog />
    </main>
  </div>
</template>

<style scoped>
.container {
  display: flex;
  justify-content: space-between;
  gap: 30px;
  margin: 0 1%;

  aside {
    width: 210px;
  }
  main {
    width: 100%;
  }
}
</style>

<!-- Responsive Website -->
<style scoped>
.mobile {
  display: none;
}
@media (max-width: 768px) {
  .desktop {
    display: none;
  }
  .mobile {
    display: block;
  }
  .content {
    margin: 0 5%;
  }
}
</style>
