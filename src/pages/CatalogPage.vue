<template>
  <div class="page">
    <h1>Каталог товаров</h1>
    <p>Перейди на <RouterLink to="/cart">корзину</RouterLink>, чтобы проверить работу состояния.</p>

    <div class="products-grid">
      <div
        v-for="product in products"
        :key="product.id"
        class="product-card"
      >
        <h3>{{ product.name }}</h3>
        <p>{{ product.price }} ₽</p>
        <button @click="addToCart(product)" class="btn-add">
          В корзину
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { useCartStore } from '../stores/cart.js'
import { RouterLink } from 'vue-router'

const cartStore = useCartStore()

const products = [
  { id: 1, name: 'Ноутбук', price: 75000 },
  { id: 2, name: 'Смартфон', price: 35000 },
  { id: 3, name: 'Наушники', price: 5000 },
  { id: 4, name: 'Клавиатура', price: 4000 }
]

const addToCart = (product) => {
  cartStore.addToCart(product)
}
</script>

<style scoped>
.products-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 1rem;
}
.product-card {
  border: 1px solid #ddd;
  padding: 1rem;
  border-radius: 6px;
}
.btn-add {
  background: #42b983;
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  cursor: pointer;
  border-radius: 4px;
}
.btn-add:hover { background: #3aa875; }
</style>
