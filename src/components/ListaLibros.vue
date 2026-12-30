<script setup>
import TarjetaLibro from './TarjetaLibro.vue'

defineProps({
  libros: {
    type: Array,
    required: true,
  },
})
</script>

<template>
  <section>
    <div class="d-flex align-items-center justify-content-between mb-3">
      <h2 class="h5 mb-0">Catálogo</h2>
      <span class="text-body-secondary small">{{ libros.length }} libros</span>
    </div>

    <div class="row g-4">
      <div v-for="libro in libros" :key="libro.id" class="col-12 col-md-6 col-xl-4">
        <TarjetaLibro :libro="libro" />
      </div>
    </div>
  </section>
</template>
