<template>
  <div class="slidev-layout sii-section">
    <img src="../assets/image8.png" absolute right-0 top-0 />
    <div class="content">
      <slot />
    </div>
  </div>
</template>

<style>
.sii-section {
  h1 {
    --uno: fixed left-20 bottom-50;
    --uno: text-5xl font-bold text-black;
  }

  .content {
    --uno: absolute top-94 left-20 text-center text-4xl text-black;
  }
}
</style>
