<script setup>
import TarjetaLibro from './TarjetaLibro.vue'

defineProps({
  libros: {
    type: Array,
    required: true,
  },
})

const emit = defineEmits(['agregar-carrito'])
</script>

<template>
  <section>
    <div class="d-flex align-items-center justify-content-between mb-3 gap-2 flex-wrap">
      <h2 class="h5 mb-0">Catálogo</h2>
      <span class="text-body-secondary small">{{ libros.length }} resultados</span>
    </div>

    <div v-if="libros.length === 0" class="alert alert-warning" role="status">
      No hay resultados para la búsqueda o el filtro seleccionado.
    </div>

    <div v-else class="row g-4">
      <div v-for="libro in libros" :key="libro.id" class="col-12 col-md-6 col-xl-4">
        <TarjetaLibro :libro="libro" @agregar="emit('agregar-carrito', $event)" />
      </div>
    </div>
  </section>
</template>
