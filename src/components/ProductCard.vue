<template>
  <div id="products" class="card">
    <img :src="product.image" :alt="product.name" />
    
    <h3>{{ product.name }}</h3>
    <p class="price">${{ product.price }}</p>

    <!-- ⭐ Rating Section -->
    <div class="rating">
      <span
        v-for="star in 5"
        :key="star"
        :class="{ filled: star <= product.rating }"
      >
        ★
      </span>
    </div>

    <button 
      class="bg-orange-400 w-full text-white px-6 py-2 mt-2 cursor-pointer hover:bg-black/80 hover:text-white/90"
      @click="openModal"
    >
      Add to Cart
    </button>

    <!-- 🔥 Modal -->
    <div v-if="showModal" class="fixed inset-0 bg-black/50 flex items-center justify-center z-50">
      <div class="bg-white p-6 rounded-lg w-96 relative">

        <!-- Close Button -->
        <button 
          class="absolute top-1 right-2 cursor-pointer text-xl font-bold"
          @click="closeModal"
        >
          ✕
        </button>

        <img :src="product.image" :alt="product.name" class="w-full h-48 object-cover rounded" />

        <h2 class="text-xl font-bold mt-3">{{ product.name }}</h2>
        <p class="text-gray-600">${{ product.price }}</p>

        <div class="mt-4 flex justify-between">
          <button 
            class="bg-gray-300 px-4 py-2 rounded cursor-pointer"
            @click="closeModal"
          >
            Cancel
          </button>

          <button 
            class="bg-orange-400 text-white px-4 py-2 rounded cursor-pointer hover:bg-black"
            @click="confirmAddToCart"
          >
            Confirm
          </button>
        </div>

      </div>
    </div>

  </div>
</template>

<script>
export default {
  name: "ProductCard",
  props: {
    product: Object
  },
  data() {
    return {
      showModal: false
    }
  },
  methods: {
    openModal() {
      this.showModal = true
    },
    closeModal() {
      this.showModal = false
    },
    confirmAddToCart() {
      this.$emit("add", this.product)
      this.closeModal()
    }
  }
}
</script>

<style scoped>
.card {
  padding: 20px;
  border: 1px solid #eee;
  border-radius: 10px;
}

.rating span {
  color: #ccc;
}

.rating .filled {
  color: orange;
}
</style>