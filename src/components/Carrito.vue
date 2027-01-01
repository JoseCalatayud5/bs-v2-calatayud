<script setup>
defineProps({
  abierto: {
    type: Boolean,
    default: false,
  },
  items: {
    type: Array,
    default: () => [],
  },
  total: {
    type: Number,
    default: 0,
  },
})

const emit = defineEmits(['cerrar', 'incrementar', 'decrementar'])
</script>

<template>
  <div
    id="carritoOffcanvas"
    class="offcanvas offcanvas-end"
    :class="{ show: abierto }"
    tabindex="-1"
    aria-labelledby="carritoOffcanvasLabel"
    :style="{ visibility: abierto ? 'visible' : 'hidden' }"
    :aria-hidden="!abierto"
  >
    <div class="offcanvas-header">
      <h2 id="carritoOffcanvasLabel" class="offcanvas-title h5">Carrito</h2>
      <button type="button" class="btn-close" aria-label="Cerrar carrito" @click="emit('cerrar')"></button>
    </div>
    <div class="offcanvas-body d-flex flex-column">
      <p v-if="items.length === 0" class="text-body-secondary mb-0">Tu carrito está vacío.</p>

      <ul v-else class="list-group list-group-flush">
        <li
          v-for="item in items"
          :key="item.id"
          class="list-group-item px-0"
        >
          <div class="d-flex justify-content-between align-items-start gap-3 mb-2">
            <div>
              <p class="fw-semibold mb-1">{{ item.titulo }}</p>
              <p class="text-body-secondary small mb-0">{{ item.precio.toFixed(2) }} € / unidad</p>
            </div>
            <span class="fw-semibold">{{ (item.precio * item.cantidad).toFixed(2) }} €</span>
          </div>

          <div class="d-flex align-items-center gap-2">
            <button
              type="button"
              class="btn btn-outline-secondary btn-sm"
              :aria-label="`Reducir cantidad de ${item.titulo}`"
              @click="emit('decrementar', item.id)"
            >
              -
            </button>
            <span class="px-2">{{ item.cantidad }}</span>
            <button
              type="button"
              class="btn btn-outline-secondary btn-sm"
              :aria-label="`Aumentar cantidad de ${item.titulo}`"
              @click="emit('incrementar', item.id)"
            >
              +
            </button>
          </div>
        </li>
      </ul>

      <div v-if="items.length > 0" class="border-top pt-3 mt-auto">
        <div class="d-flex justify-content-between align-items-center">
          <span class="fw-semibold">Total</span>
          <span class="fs-5 fw-bold">{{ total.toFixed(2) }} €</span>
        </div>
      </div>
    </div>
  </div>

  <div v-if="abierto" class="offcanvas-backdrop fade show" @click="emit('cerrar')"></div>
</template>
