<script setup>
import ProductItem from "./ProductItem.vue"

defineProps({
  products:Array
})

const emit = defineEmits([
  "deleteProduct",
  "editProduct"
])
</script>

<template>

  <div class="list">

    <ProductItem
      v-for="product in products"
      :key="product.id"
      :product="product"
      @deleteProduct="emit('deleteProduct',$event)"
      @editProduct="emit('editProduct',$event)"
    />

  </div>

</template>

<style scoped>
.list{
  display:flex;
  flex-direction:column;
  gap:15px;
}
</style>