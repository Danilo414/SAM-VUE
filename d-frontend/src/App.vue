<template>
  <v-app>
    <v-main>
      <v-container>
        <!-- Title -->
        <h1 class="text-h4 font-weight-bold mb-6 text-center">
          🎮 Video Game Store
        </h1>

        <!-- Add Product Modal -->
        <AddProductModal @add-product="addProduct" />

        <!-- Products Table -->
        <ProductsTable 
          :products="products" 
          @delete-product="deleteProduct" 
        />
      </v-container>
    </v-main>
  </v-app>
</template>

<script setup>
import { ref } from 'vue'
import AddProductModal from './components/AddProductModal.vue'
import ProductsTable from './components/ProductsTable.vue'

const products = ref([
  {
    title: 'Persona 5 Royal',
    publisher: 'Atlus',
    price: 59, // keep number
    description: 'A stylish JRPG about the Phantom Thieves.'
  },
  {
    title: 'GTA V',
    publisher: 'Rockstar Games',
    price: 29,
    description: 'Open-world action game set in Los Santos.'
  },
  {
    title: 'Half Life 2',
    publisher: 'Valve',
    price: 3,
    description: 'EPIC GAME!'
  }
])

function addProduct(newProduct) {
  // Ensure price stays a number
  newProduct.price = Number(newProduct.price)
  products.value.push(newProduct)
}

function deleteProduct(index) {
  products.value.splice(index, 1)
}
</script>
