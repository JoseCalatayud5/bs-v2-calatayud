<script setup>
defineProps({
  generos: {
    type: Array,
    default: () => [],
  },
})

const busqueda = defineModel('busqueda', { type: String, default: '' })
const genero = defineModel('genero', { type: String, default: 'todos' })
const orden = defineModel('orden', { type: String, default: 'relevancia' })
</script>

<template>
  <section class="card shadow-sm mb-4">
    <div class="card-body">
      <h2 class="h5 mb-3">Buscar libros</h2>

      <div class="row g-3">
        <div class="col-12 col-md-6">
          <label for="buscar-libro" class="form-label">Título o autor</label>
          <input
            id="buscar-libro"
            v-model="busqueda"
            type="search"
            class="form-control"
            placeholder="Ej. Dune, Tolkien..."
          />
        </div>

        <div class="col-12 col-md-3">
          <label for="filtro-genero" class="form-label">Género</label>
          <select id="filtro-genero" v-model="genero" class="form-select">
            <option value="todos">Todos</option>
            <option v-for="item in generos" :key="item" :value="item">
              {{ item }}
            </option>
          </select>
        </div>

        <div class="col-12 col-md-3">
          <label for="orden-precio" class="form-label">Ordenar por</label>
          <select id="orden-precio" v-model="orden" class="form-select">
            <option value="relevancia">Relevancia</option>
            <option value="precio-asc">Precio: menor a mayor</option>
            <option value="precio-desc">Precio: mayor a menor</option>
          </select>
        </div>
      </div>
    </div>
  </section>
</template>
