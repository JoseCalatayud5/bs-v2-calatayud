<script setup>
const busqueda = defineModel('busqueda', { type: String, default: '' })
</script>

<template>
  <section class="card shadow-sm mb-4">
    <div class="card-body">
      <h2 class="h5 mb-3">Buscar libros</h2>
      <label for="buscar-libro" class="form-label">Título o autor</label>
      <input
        id="buscar-libro"
        v-model="busqueda"
        type="search"
        class="form-control"
        placeholder="Ej. Dune, Tolkien..."
      />
    </div>
  </section>
</template>
