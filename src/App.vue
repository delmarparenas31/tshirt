<script>
import Navbar from './components/Navbar.vue'
import Hero from './components/Hero.vue'
import ProductCard from './components/ProductCard.vue'
import Footer from './components/Footer.vue'
import CartSection from './components/CartSection.vue'

export default {
  name: "App",
  components: {
    Navbar,
    Hero,
    ProductCard,
    Footer,
    CartSection
  },
  data() {
    return {
      cart: [],
      products: [
        {
          id: 1,
          name: "Classic White Tee",
          price: 29,
          rating: 4,
          image: "https://images.unsplash.com/photo-1571455786673-9d9d6c194f90?q=80&w=1170&auto=format&fit=crop&ixlib=rb-4.1.0"
        },
        {
          id: 2,
          name: "Street Orange Tee",
          price: 35,
          rating: 5,
          image: "https://images.unsplash.com/photo-1503342217505-b0a15ec3261c"
        },
        {
          id: 3,
          name: "Minimal Black Tee",
          price: 32,
          rating: 3,
          image: "https://images.unsplash.com/photo-1583743814966-8936f5b7be1a"
        }
      ],
      prodSect: true,
      cartSect: false,
      prodCard: true,
      heroSect: true,
    }
  },
  methods: {
    addToCart(product) {
      this.cart.push(product)
    },
    removeFromCart(index) {
      this.cart.splice(index, 1)
    },
    cartSect1(){
      this.prodCard = false;
      this.heroSect = false;
      this.prodSect = false;
      this.cartSect = true;
    },
    website(){
    this.prodCard = true;
      this.heroSect = true;
      this.prodSect = true;
      this.cartSect = false;
    }
  }
}
</script>

<template>
  <div>
    <Navbar :cartCount="cart.length" @gotoCart="cartSect1"/>
    <Hero v-if="heroSect"/>

    <section v-if="prodSect" class="products container">
      <h2>Our Collection</h2>
      <div class="grid">
        <ProductCard v-if="prodCard" v-for="product in products" :key="product.id" :product="product" @add="addToCart" />
      </div>
    </section>

    <!-- Add the Cart Section here -->
    <CartSection v-if="cartSect" :cart="cart" @remove="removeFromCart" @gotoHome="website"/>

    <Footer />
  </div>
</template>