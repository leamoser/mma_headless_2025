<script setup>
const props = defineProps({
  blok: {required: true, type: Object}
})
</script>

<template>
  <main class="p-4 my-2 border border-black" v-editable="blok">
    <mark>Page.vue</mark>
    <StoryblokComponent v-for="blok in blok.components" :key="blok._uid" :blok="blok"/>
  </main>
</template>
