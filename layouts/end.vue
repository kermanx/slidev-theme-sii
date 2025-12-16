<template>
  <div class="slidev-layout sii-end">
    <img src="../assets/image5.png" absolute left-0 right-0 top--40 />
    <div class="content">
      <slot />
    </div>
  </div>
</template>

<style>
.sii-end {
  .content {
    --uno: fixed left-10 top-0 bottom-0 flex flex-col justify-center items-left text-6xl font-bold;
  }
}
</style>
