<template>
  <div class="slidev-layout sii-cover">
    <img src="../assets/image6.png" absolute left-0 right-0 top--90 />
    <div absolute left-0 right-0 top-84 bottom-0 bg-white />
    <div class="content">
      <slot />
    </div>
  </div>
</template>

<style>
.sii-cover {
  h1 {
    --uno: text-center fixed left-0 right-0 top-40;
    --uno: text-6xl font-bold text-shadow-lg text-white;
  }

  .content {
    color: rgb(47, 85, 151);
    --uno: absolute top-100 left-0 right-0 text-center text-3xl font-bold text-shadow-lg;
  }
}
</style>
