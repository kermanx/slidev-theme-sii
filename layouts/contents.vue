<template>
  <div class="slidev-layout sii-contents">
    <img src="../assets/image4.jpeg" absolute left-24 top-50 w-20 />
    <div absolute left-48 top-58 text-6xl>目录</div>
    <div class="content">
      <slot />
    </div>
  </div>
</template>

<style>
.sii-contents {
  color: rgb(47, 85, 151);

  .content {
    --uno: absolute left-120 top-0 bottom-0 text-5xl flex flex-col justify-center;

    ol {
      list-style: decimal;
    }

    li {
      margin-bottom: 1em;
    }
  }
}
</style>
