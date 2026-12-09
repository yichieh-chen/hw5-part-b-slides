<template>
  <div class="bg pointer-events-none" aria-hidden="true" :style="{ background: 'radial-gradient(ellipse 70% 60% at 15% 100%, rgba(24, 84, 154, 0.28), transparent 70%), #000' }" />
</template>

<style scoped>
.bg {
  position: absolute;
  inset: 0;
  z-index: -10;
}
</style>
