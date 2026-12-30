<script setup>
defineProps({
  libros: {
    type: Array,
    required: true,
  },
})
</script>

<template>
  <section>
    <h2 class="h5 mb-3">Catálogo</h2>
    <p class="text-body-secondary mb-0">Libros cargados: {{ libros.length }}</p>
  </section>
</template>
