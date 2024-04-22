<script setup>
import HeaderCarousel from '@/components/headers/HeaderCarousel.vue'
import HeaderCarouselMobile from '@/components/headers/HeaderCarouselMobile.vue'
import NavigationBar from '@/components/navigations/NavigationBar.vue'
</script>

<template>
  <!-- Navigation Start -->
  <div class="desktop">
    <NavigationBar />
  </div>
  <div class="mobile"></div>
  <!-- Navigation End -->

  <!-- Header Start -->
  <div class="desktop">
    <HeaderCarousel />
  </div>
  <div class="mobile">
    <HeaderCarouselMobile />
  </div>
  <!-- Header End -->
</template>

<!-- Style Header Carousel Desktop & Mobile -->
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
}
</style>

<!-- Style Navigation Desktop & Mobile -->
<style scoped></style>
