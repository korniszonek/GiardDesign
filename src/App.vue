<script setup lang="ts">
import Navi from './components/Navi.vue'
import HeroBlock from './components/HeroBlock.vue'
import OfertaBlock from './components/OfertaBlock.vue'
import OfirmieBlock from './components/OfirmieBlock.vue'
import RealizacjeBlock from './components/RealizacjeBlock.vue';
import InstagramBlock from './components/InstagramBlock.vue';
import FooterBlock from './components/FooterBlock.vue';
</script>

<template>
  <div>
    <Navi/>
    <main>
      <HeroBlock/>
      <OfertaBlock/>
      <OfirmieBlock/>
      <RealizacjeBlock/>
      <InstagramBlock/>
      <FooterBlock/>
    </main>
  </div>
</template>

<style scoped></style>
