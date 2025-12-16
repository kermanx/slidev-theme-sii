<template>
  <div class="slidev-layout sii-cover2">
    <img src="../assets/image7.png" absolute left-0 right-0 top-0 />
    <div class="content">
      <slot />
    </div>
  </div>
</template>

<style>
.sii-cover2 {
  h1 {
    --uno: text-center fixed left-0 right-0 top-40;
    --uno: text-6xl font-bold text-black;
  }

  .content {
    --uno: absolute top-100 left-0 right-0 text-center text-3xl text-black font-bold;
  }
}
</style>
