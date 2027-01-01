<script setup>
import { computed, ref } from 'vue'
import librosData from './data/libros.json'
import Buscador from './components/Buscador.vue'
import Carrito from './components/Carrito.vue'
import ListaLibros from './components/ListaLibros.vue'

const libros = librosData
const busqueda = ref('')

const librosFiltrados = computed(() => {
  const termino = busqueda.value.trim().toLowerCase()

  if (!termino) return libros

  return libros.filter((libro) => {
    const titulo = libro.titulo.toLowerCase()
    const autor = libro.autor.toLowerCase()
    return titulo.includes(termino) || autor.includes(termino)
  })
})
</script>

<template>
  <main class="container py-4">
    <header class="mb-4">
      <p class="text-uppercase text-primary fw-semibold mb-1">BS-V2 · Vue + Bootstrap</p>
      <h1 class="h2 mb-1">Catálogo de libros</h1>
      <p class="text-body-secondary mb-0">
        Busca libros, filtra por género y añade tus favoritos al carrito.
      </p>
    </header>

    <div class="row g-4">
      <div class="col-12 col-lg-8">
        <Buscador v-model:busqueda="busqueda" />
        <ListaLibros :libros="librosFiltrados" />
      </div>
      <div class="col-12 col-lg-4">
        <Carrito />
      </div>
    </div>
  </main>
</template>
