<script setup>
import { computed, ref, watch } from 'vue'
import librosData from './data/libros.json'
import Buscador from './components/Buscador.vue'
import Carrito from './components/Carrito.vue'
import ListaLibros from './components/ListaLibros.vue'

const CARRITO_STORAGE_KEY = 'bs-v2-carrito'

function cargarCarrito() {
  try {
    const raw = localStorage.getItem(CARRITO_STORAGE_KEY)
    if (!raw) return []

    const parsed = JSON.parse(raw)
    return Array.isArray(parsed) ? parsed : []
  } catch {
    return []
  }
}

const libros = librosData
const busqueda = ref('')
const generoSeleccionado = ref('todos')
const orden = ref('relevancia')
const carritoAbierto = ref(false)
const carrito = ref(cargarCarrito())
const paginaActual = ref(1)
const librosPorPagina = 6

watch(
  carrito,
  (valor) => {
    localStorage.setItem(CARRITO_STORAGE_KEY, JSON.stringify(valor))
  },
  { deep: true },
)

const generos = computed(() => {
  return [...new Set(libros.map((libro) => libro.genero))].sort()
})

const librosFiltrados = computed(() => {
  const termino = busqueda.value.trim().toLowerCase()

  let resultado = libros.filter((libro) => {
    const coincideTexto =
      !termino ||
      libro.titulo.toLowerCase().includes(termino) ||
      libro.autor.toLowerCase().includes(termino)

    const coincideGenero =
      generoSeleccionado.value === 'todos' || libro.genero === generoSeleccionado.value

    return coincideTexto && coincideGenero
  })

  if (orden.value === 'precio-asc') {
    resultado = [...resultado].sort((a, b) => a.precio - b.precio)
  }

  if (orden.value === 'precio-desc') {
    resultado = [...resultado].sort((a, b) => b.precio - a.precio)
  }

  return resultado
})

const totalPaginas = computed(() => {
  return Math.max(1, Math.ceil(librosFiltrados.value.length / librosPorPagina))
})

const librosPaginados = computed(() => {
  const inicio = (paginaActual.value - 1) * librosPorPagina
  return librosFiltrados.value.slice(inicio, inicio + librosPorPagina)
})

watch([busqueda, generoSeleccionado, orden], () => {
  paginaActual.value = 1
})

watch(totalPaginas, (valor) => {
  if (paginaActual.value > valor) paginaActual.value = valor
})

const totalCarrito = computed(() => {
  return carrito.value.reduce((acc, item) => acc + item.precio * item.cantidad, 0)
})

function agregarAlCarrito(libro) {
  const item = carrito.value.find((entry) => entry.id === libro.id)

  if (item) {
    item.cantidad += 1
  } else {
    carrito.value.push({ ...libro, cantidad: 1 })
  }

  carritoAbierto.value = true
}

function incrementarCantidad(id) {
  const item = carrito.value.find((entry) => entry.id === id)
  if (item) item.cantidad += 1
}

function decrementarCantidad(id) {
  const item = carrito.value.find((entry) => entry.id === id)
  if (!item) return

  if (item.cantidad > 1) {
    item.cantidad -= 1
  } else {
    carrito.value = carrito.value.filter((entry) => entry.id !== id)
  }
}

function cambiarPagina(pagina) {
  if (pagina < 1 || pagina > totalPaginas.value) return
  paginaActual.value = pagina
}
</script>

<template>
  <main class="container py-4">
    <header class="d-flex flex-wrap align-items-start justify-content-between gap-3 mb-4">
      <div>
        <p class="text-uppercase text-primary fw-semibold mb-1">BS-V2 · Vue + Bootstrap</p>
        <h1 class="h2 mb-1">Catálogo de libros</h1>
        <p class="text-body-secondary mb-0">
          Busca libros, filtra por género y añade tus favoritos al carrito.
        </p>
      </div>
      <button type="button" class="btn btn-outline-primary" @click="carritoAbierto = true">
        Ver carrito
      </button>
    </header>

    <Buscador
      v-model:busqueda="busqueda"
      v-model:genero="generoSeleccionado"
      v-model:orden="orden"
      :generos="generos"
    />
    <ListaLibros
      :libros="librosPaginados"
      :total-resultados="librosFiltrados.length"
      :pagina-actual="paginaActual"
      :total-paginas="totalPaginas"
      @agregar-carrito="agregarAlCarrito"
      @cambiar-pagina="cambiarPagina"
    />

    <Carrito
      :abierto="carritoAbierto"
      :items="carrito"
      :total="totalCarrito"
      @cerrar="carritoAbierto = false"
      @incrementar="incrementarCantidad"
      @decrementar="decrementarCantidad"
    />
  </main>
</template>
