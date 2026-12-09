<template>
  <!-- Black background with a soft, low-contrast glow in two opposite corners. -->
  <div class="bg pointer-events-none" aria-hidden="true" />
</template>

<style scoped>
.bg {
  position: absolute;
  inset: 0;
  z-index: -10;
  background:
    radial-gradient(circle at 0% 100%, rgb(70 110 160 / 0.16), transparent 45%),
    radial-gradient(circle at 100% 0%, rgb(70 110 160 / 0.10), transparent 40%),
    #000;
}
</style>
