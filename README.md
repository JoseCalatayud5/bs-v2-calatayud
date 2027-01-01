# BS-V2 — Catálogo de libros con carrito

Aplicación web desarrollada con **Vue 3 + Vite** y **Bootstrap 5** que muestra un catálogo de libros con búsqueda, filtros, ordenación y un carrito lateral.

## Funcionalidades

- Catálogo de 12 libros cargados desde un archivo JSON local.
- Búsqueda en tiempo real por título o autor.
- Filtro por género mediante selector.
- Ordenación por precio (menor a mayor / mayor a menor).
- Añadir libros al carrito desde cada tarjeta.
- Carrito lateral en **offcanvas** de Bootstrap.
- Control de cantidades con botones `+` y `-`.
- Cálculo del precio total del carrito.
- Mensaje “No hay resultados” cuando no hay coincidencias.
- Diseño responsive para móvil, tablet y escritorio.
- Ampliación: persistencia del carrito en `localStorage`.
- Ampliación: paginación del catálogo.

## Requisitos previos

- Node.js (versión LTS recomendada)
- npm

## Instalación y ejecución

```bash
npm install
npm run dev
```

Vite mostrará la URL local (normalmente `http://localhost:5173`).

Otros comandos:

```bash
npm run build     # Build de producción
npm run preview   # Previsualización de la build
```

## Estructura de componentes

```text
src/
├── main.js                 # Punto de entrada; importa Bootstrap CSS/JS y estilos propios
├── App.vue                 # Estado principal, filtros, carrito y lógica de la app
├── style.css               # Estilos propios mínimos
├── data/
│   └── libros.json         # Datos locales de los libros
└── components/
    ├── Buscador.vue        # Búsqueda, filtro por género y ordenación
    ├── ListaLibros.vue     # Grid del catálogo y mensaje "No hay resultados"
    ├── TarjetaLibro.vue    # Tarjeta de libro y botón "Añadir al carrito"
    └── Carrito.vue         # Offcanvas del carrito, cantidades y total
```

## Decisiones técnicas

- **Estado reactivo:** se usa `ref` para búsqueda, filtros, orden, estado del offcanvas y carrito.
- **Cálculos derivados:** se usa `computed` para la lista de géneros, el listado filtrado/ordenado y el total del carrito.
- **Formulario/filtros:** se usa `v-model` (`defineModel`) para comunicar los controles de `Buscador.vue` con `App.vue`.
- **Comunicación entre componentes:** `props` para enviar datos y `emit` para acciones (`agregar`, `cerrar`, `incrementar`, `decrementar`).
- **Offcanvas:** se utiliza la estructura y estilos de offcanvas de Bootstrap, controlada desde Vue.
- **Persistencia (ampliación):** el carrito se guarda y recupera desde `localStorage`.
- **Paginación (ampliación):** el catálogo se muestra paginado y se reinicia a la primera página al cambiar búsqueda/filtros/orden.

## Origen del código y recursos

- Código desarrollado para la práctica BS-V2.
- Documentación consultada:
  - [Vue.js](https://vuejs.org/guide/)
  - [Bootstrap](https://getbootstrap.com/docs/)
  - [Vite](https://vite.dev/)
- Se utilizó apoyo puntual de herramientas de IA para revisar la redacción del README y resolver dudas menores de sintaxis; el código fue comprendido y adaptado por el autor.
