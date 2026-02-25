<template>
    <div class="mt-25 px-30 overflow-auto h-90 mx-10 border-orange-500 border-3 rounded-lg shadow-lg">
        <h2 class="mb-5 text-center mt-5">Your Cart</h2>
        <div v-if="cart.length === 0">
            <p>Your cart is empty.</p>
        </div>
        <ul v-else>
            <li v-for="(item, index) in cart" :key="index">
                <img :src="item.image" alt="" class="cart-image" />
                <div class="cart-info">
                        <p>{{ item.name }} - ${{ item.price }}</p>
                    <button @click="$emit('remove', index)">Remove</button>
                </div>
            </li>
        </ul>
        <p v-if="cart.length > 0" class="total flex justify-center py-10">
            Total: ${{ total.toFixed(2) }}
        </p>
    </div>
    <div class="flex justify-center mt-13">
        <button @click="gotoHome" class="bg-orange-500 px-20 py-5 text-white font-bold cursor-pointer">BACK</button>
    </div>
</template>

<script>
export default {
    name: "CartSection",
    props: {
        cart: {
            type: Array,
            required: true
        }
    },
    computed: {
        total() {
            return this.cart.reduce((sum, item) => sum + item.price, 0);
        }
    },
    methods: {
        gotoHome(){
            this.$emit('gotoHome')
        }
    }
}
</script>

<style scoped>
.cart-section {
    border: 2px solid #ddd;
    padding: 20px;
    margin: 20px 0;
}

.cart-section ul {
    list-style: none;
    padding: 0;
}

.cart-section li {
    display: flex;
    align-items: center;
    margin-bottom: 10px;
}

.cart-image {
    width: 50px;
    height: 50px;
    object-fit: cover;
    margin-right: 10px;
}

.cart-info {
    display: flex;
    justify-content: space-between;
    width: 100%;
}

.cart-info button {
    background-color: #f97316;
    color: white;
    border: none;
    padding: 5px 10px;
    cursor: pointer;
}

.total {
    font-weight: bold;
    margin-top: 10px;
}
</style>