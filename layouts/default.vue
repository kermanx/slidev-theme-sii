<template>
  <div class="slidev-layout sii-default" :class="background !== 'white' ? 'bg-img' : ''">
    <img v-if="background === 'white'" src="../assets/image4.jpeg" absolute top-8 right-60 w-10 />
    <img v-if="background === 'white'" src="../assets/image2.png" absolute top-12 right-20 h-10 />
    <div class="content">
      <slot />
    </div>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  background?: string
}>()
</script>

<style>
.sii-default {
  &.bg-img {
    background-image: url('../assets/image10.png');
    background-size: cover;
    background-position: center;
  }

  h1 {
    --uno: fixed left-8 top-8;
    --uno: text-5xl font-bold text-black pl-4;
    color: rgb(47, 85, 151);
    border-left: solid 12px #7187AE;
  }

  .content {
    --uno: absolute top-40 left-18 text-4xl text-black;
  }
}
</style>
