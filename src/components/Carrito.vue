<script setup>
defineProps({
  abierto: {
    type: Boolean,
    default: false,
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
      <p class="text-body-secondary mb-0">Tu carrito está vacío.</p>
    </div>
  </div>

  <div v-if="abierto" class="offcanvas-backdrop fade show" @click="emit('cerrar')"></div>
</template>
