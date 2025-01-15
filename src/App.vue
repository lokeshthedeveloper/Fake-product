<template>
  <div>
    <div v-if="products.length" class="product-grid">
      <ProductCard
        v-for="product in products"
        :key="product.id"
        :title="product.title"
        :image="product.image"
        :price="product.price"
        :description="product.description"
      />
    </div>
    <p v-else>Loading products...</p>
  </div>
</template>

<script setup>
import { computed, onMounted } from 'vue'
import { useStore } from 'vuex'
import ProductCard from './components/ProductCard.vue'

const store = useStore()

const products = computed(() => store.getters.products)

onMounted(() => {
  store.dispatch('fetchProducts')
})
</script>

<style>
.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 16px;
  padding: 16px;
}
</style>
