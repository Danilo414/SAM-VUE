<template>
  <div>
    <v-btn color="primary" @click="dialog = true">Add Product</v-btn>

    <v-dialog v-model="dialog" max-width="600px">
      <v-card>
        <v-card-title>Add a New Product</v-card-title>
        <v-card-text>
          <v-text-field label="Title" v-model="form.title" />
          <v-text-field label="Publisher" v-model="form.publisher" />
          <v-text-field label="Price" type="number" v-model="form.price" />
          <v-textarea label="Description" v-model="form.description" />
        </v-card-text>
        <v-card-actions>
          <v-btn text @click="dialog = false">Cancel</v-btn>
          <v-btn color="primary" @click="submit">Save</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const dialog = ref(false)
const form = ref({
  title: '',
  publisher: '',
  price: '',
  description: ''
})

const emit = defineEmits(['add-product'])

function submit() {
  emit('add-product', { ...form.value })
  form.value = { title: '', publisher: '', price: '', description: '' }
  dialog.value = false
}
</script>
