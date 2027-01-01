<script setup>
import TarjetaLibro from './TarjetaLibro.vue'

defineProps({
  libros: {
    type: Array,
    required: true,
  },
  totalResultados: {
    type: Number,
    default: 0,
  },
  paginaActual: {
    type: Number,
    default: 1,
  },
  totalPaginas: {
    type: Number,
    default: 1,
  },
})

const emit = defineEmits(['agregar-carrito', 'cambiar-pagina'])
</script>

<template>
  <section>
    <div class="d-flex align-items-center justify-content-between mb-3 gap-2 flex-wrap">
      <h2 class="h5 mb-0">Catálogo</h2>
      <span class="text-body-secondary small">{{ totalResultados }} resultados</span>
    </div>

    <div v-if="libros.length === 0" class="alert alert-warning" role="status">
      No hay resultados para la búsqueda o el filtro seleccionado.
    </div>

    <div v-else class="row g-4">
      <div v-for="libro in libros" :key="libro.id" class="col-12 col-md-6 col-xl-4">
        <TarjetaLibro :libro="libro" @agregar="emit('agregar-carrito', $event)" />
      </div>
    </div>

    <nav v-if="totalPaginas > 1" class="mt-4" aria-label="Paginación del catálogo">
      <ul class="pagination justify-content-center flex-wrap mb-0">
        <li class="page-item" :class="{ disabled: paginaActual === 1 }">
          <button
            type="button"
            class="page-link"
            :disabled="paginaActual === 1"
            @click="emit('cambiar-pagina', paginaActual - 1)"
          >
            Anterior
          </button>
        </li>

        <li
          v-for="pagina in totalPaginas"
          :key="pagina"
          class="page-item"
          :class="{ active: pagina === paginaActual }"
        >
          <button type="button" class="page-link" @click="emit('cambiar-pagina', pagina)">
            {{ pagina }}
          </button>
        </li>

        <li class="page-item" :class="{ disabled: paginaActual === totalPaginas }">
          <button
            type="button"
            class="page-link"
            :disabled="paginaActual === totalPaginas"
            @click="emit('cambiar-pagina', paginaActual + 1)"
          >
            Siguiente
          </button>
        </li>
      </ul>
    </nav>
  </section>
</template>
