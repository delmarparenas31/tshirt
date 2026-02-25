<template>
  <nav class="bg-white shadow fixed w-full z-50 top-0">
    <div class="container mx-auto flex items-center justify-between p-4">

      <!-- Logo -->
      <div class="text-xl font-bold">
        <span class="text-orange-400">Company</span>Name
      </div>

      <!-- Desktop Menu -->
      <div class="hidden md:flex items-center gap-8">
        <a href="#hero" class="hover:text-orange-400 transition">Home</a>
        <a href="#about" class="hover:text-orange-400 transition">About</a>
        <a href="#products" class="hover:text-orange-400 transition">Products</a>
      </div>

      <!-- Cart -->
      <div @click="gotoCart" class="text-orange-400 cursor-pointer hidden md:block">
        🛒 Cart ({{ cartCount }})
      </div>

      <!-- Hamburger Button -->
      <button 
        @click="toggleMenu" 
        class="md:hidden focus:outline-none"
      >
        <svg class="w-7 h-7 transition-transform duration-300"
             :class="{ 'rotate-90': menuOpen }"
             fill="none" 
             stroke="currentColor" 
             stroke-width="2" 
             viewBox="0 0 24 24">
          <path v-if="!menuOpen" stroke-linecap="round" stroke-linejoin="round"
            d="M4 6h16M4 12h16M4 18h16" />
          <path v-else stroke-linecap="round" stroke-linejoin="round"
            d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </div>

    <!-- 🔥 Mobile Dropdown Menu -->
    <transition name="slide">
      <div v-if="menuOpen" class="md:hidden bg-white shadow-lg border-t">

        <a @click="closeMenu" href="#hero"
          class="block px-6 py-4 border-b hover:bg-orange-50 hover:text-orange-500">
          Home
        </a>

        <a @click="closeMenu" href="#about"
          class="block px-6 py-4 border-b hover:bg-orange-50 hover:text-orange-500">
          About
        </a>

        <a @click="closeMenu" href="#products"
          class="block px-6 py-4 border-b hover:bg-orange-50 hover:text-orange-500">
          Products
        </a>

        <div 
          @click="gotoCart"
          class="px-6 py-4 text-orange-500 font-semibold cursor-pointer hover:bg-orange-50"
        >
          🛒 Cart ({{ cartCount }})
        </div>

      </div>
    </transition>
  </nav>
</template>

<script>
export default {
  name: "Navbar",
  props: {
    cartCount: {
      type: Number,
      required: true
    }
  },
  data() {
    return {
      menuOpen: false
    }
  },
  methods: {
    toggleMenu() {
      this.menuOpen = !this.menuOpen
    },
    closeMenu() {
      this.menuOpen = false
    },
    gotoCart() {
      this.$emit('goto-cart')
      this.closeMenu()
    }
  }
}
</script>

<style scoped>
/* 🔥 Slide Animation */
.slide-enter-active,
.slide-leave-active {
  transition: all 0.3s ease;
}

.slide-enter-from,
.slide-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}
</style>