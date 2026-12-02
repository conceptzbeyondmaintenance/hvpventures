<script setup>
defineProps({
  lead: { type: String, default: '' },
  label: { type: String, default: 'Essential ingredients worldwide' },
})
</script>

<template>
  <section class="page-hero">
    <div class="container">
      <div class="page-hero__inner">
        <slot name="crumbs" />
        <div class="eyebrow">{{ label }}</div>
        <h1><slot /></h1>
        <p v-if="lead" class="page-hero__lead">{{ lead }}</p>
      </div>
    </div>
  </section>
</template>
