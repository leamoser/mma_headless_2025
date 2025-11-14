<script setup>
const props = defineProps({
  blok: { required: true, type: Object }
})
</script>

<template>
  <section class="p-4 my-2 border border-black" v-editable="blok">
    <mark>OverviewTestimonials.vue</mark>
  </section>
</template>
