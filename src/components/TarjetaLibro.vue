<script setup>
defineProps({
  libro: {
    type: Object,
    required: true,
  },
})
</script>

<template>
  <article class="card h-100 shadow-sm">
    <img :src="libro.imagen" class="card-img-top" :alt="`Portada de ${libro.titulo}`" />
    <div class="card-body d-flex flex-column">
      <p class="text-body-secondary small mb-1">{{ libro.genero }}</p>
      <h3 class="h5 card-title">{{ libro.titulo }}</h3>
      <p class="card-text text-body-secondary mb-2">{{ libro.autor }}</p>
      <p class="fw-semibold mb-0 mt-auto">{{ libro.precio.toFixed(2) }} €</p>
    </div>
  </article>
</template>
