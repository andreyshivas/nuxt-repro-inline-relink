<template>
  <div class="styled-box">
    <p>styled box</p>
    <NuxtLink to="/other">
      other
    </NuxtLink>
  </div>
</template>

<style>
.styled-box {
  --repro-token: inlined;
  background: rebeccapurple;
  color: white;
  padding: 20px;
}
</style>
