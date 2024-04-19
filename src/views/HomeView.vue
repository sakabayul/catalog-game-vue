<script setup>
import HeaderCarousel from '@/components/HeaderCarousel.vue'
import HeaderCarouselMobile from '@/components/HeaderCarouselMobile.vue'
</script>

<template>
  <!-- Header Start -->
  <div class="desktop">
    <HeaderCarousel />
  </div>
  <div class="mobile">
    <HeaderCarouselMobile />
  </div>
  <!-- Header End -->
</template>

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
