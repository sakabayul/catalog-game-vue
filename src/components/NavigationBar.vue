<script setup></script>

<template>
  <div class="navigation">
    <nav>
      <RouterLink to="/">Home</RouterLink>
      <RouterLink to="/about">About</RouterLink>
    </nav>
  </div>
</template>

<style scoped>
.navigation {
  margin: 0 5%;
}
nav {
  height: 50px;
  display: flex;
  align-items: center;
  position: absolute;
  z-index: 100;
}
nav a {
  color: #eee;
  margin-right: 40px;
  transition: ease 0.5s;
}
nav a:hover {
  color: rgb(255, 255, 255);
  filter: drop-shadow(1px 1px 3px white);
  transition: ease 0.5s;
}
</style>
