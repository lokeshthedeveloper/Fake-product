<template>
  <div class="product-card">
    <img :src="image" alt="Product image" class="product-image" />
    <h3 class="product-title">{{ title }}</h3>
    <p class="product-price">$ {{ price }}</p>
    <p class="product-description">{{ description }}</p>
  </div>
</template>

<script setup>
defineProps({
  title: {
    type: String,
    required: true,
  },
  image: {
    type: String,
    required: true,
  },
  price: {
    type: Number,
    required: true,
  },
  description: {
    type: String,
    required: true,
  },
})
</script>

<style>
.product-card {
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 16px;
  text-align: center;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s ease;
}
.product-card:hover {
  transform: translateY(-5px);
}
.product-image {
  max-width: 100%;
  height: auto;
  border-radius: 8px;
  margin-bottom: 8px;
}
.product-title {
  font-size: 18px;
  margin: 8px 0;
}
.product-price {
  color: #e67e22;
  font-size: 16px;
  font-weight: bold;
}
.product-description {
  font-size: 14px;
  color: #555;
  line-height: 1.4;
}
</style>
