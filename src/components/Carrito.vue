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
})

const emit = defineEmits(['cerrar'])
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
    <div class="offcanvas-body">
      <p v-if="items.length === 0" class="text-body-secondary mb-0">Tu carrito está vacío.</p>

      <ul v-else class="list-group list-group-flush">
        <li
          v-for="item in items"
          :key="item.id"
          class="list-group-item px-0 d-flex justify-content-between align-items-start gap-3"
        >
          <div>
            <p class="fw-semibold mb-1">{{ item.titulo }}</p>
            <p class="text-body-secondary small mb-0">
              {{ item.cantidad }} x {{ item.precio.toFixed(2) }} €
            </p>
          </div>
          <span class="fw-semibold">{{ (item.precio * item.cantidad).toFixed(2) }} €</span>
        </li>
      </ul>
    </div>
  </div>

  <div v-if="abierto" class="offcanvas-backdrop fade show" @click="emit('cerrar')"></div>
</template>
