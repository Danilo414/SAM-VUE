<template>
  <v-table>
    <thead>
      <tr>
        <th class="text-left">Title</th>
        <th class="text-left">Publisher</th>
        <th class="text-left">Price</th>
        <th class="text-left">Description</th>
        <th class="text-left">Actions</th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="(product, index) in products" :key="index">
        <td>{{ product.title }}</td>
        <td>{{ product.publisher }}</td>
        <td>{{ formatPrice(product.price) }}</td>
        <td>{{ product.description }}</td>
        <td>
          <v-btn color="error" @click="$emit('delete-product', index)">
            Delete
          </v-btn>
        </td>
      </tr>
    </tbody>
  </v-table>
</template>

<script setup>
defineProps({
  products: {
    type: Array,
    required: true
  }
})

// Format price as USD currency
function formatPrice(price) {
  return new Intl.NumberFormat('en-US', {
    style: 'currency',
    currency: 'USD'
  }).format(price)
}
</script>
