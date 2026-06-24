<script setup>
const { product } = defineProps({
  product: Object
})

const emit = defineEmits([
  "deleteProduct",
  "editProduct"
])

function supprimer() {
  emit("deleteProduct", product.id)
}

function modifier() {
  emit("editProduct", product.id)
}
</script>

<template>

  <div class="product-card">

    <div class="infos">

      <h3>
        {{ product.nom }}
      </h3>

      <span class="categorie">
        {{ product.categorie }}
      </span>

      <p class="prix">
        {{ product.prix }} FCFA
      </p>

      <p
        class="quantite"
        :class="{ faible: product.quantite < 5 }"
      >
        Stock : {{ product.quantite }}
      </p>

      <p class="date">
        Ajouté le {{ product.date }}
      </p>

    </div>

    <div class="actions">

      <button
        class="edit-btn"
        @click="modifier"
      >
        Modifier
      </button>

      <button
        class="delete-btn"
        @click="supprimer"
      >
        Supprimer
      </button>

    </div>

  </div>

</template>

<style scoped>
.product-card{
  background:white;
  padding:20px;
  border-radius:18px;
  display:flex;
  justify-content:space-between;
  align-items:center;
  box-shadow:0 10px 25px rgba(0,0,0,.05);
}

.categorie{
  display:inline-block;
  margin-top:10px;
  padding:6px 12px;
  border-radius:999px;
  background:#dbeafe;
  color:#1d4ed8;
  font-size:13px;
}

.prix{
  margin-top:10px;
  font-weight:600;
}

.quantite{
  margin-top:8px;
}

.faible{
  color:#dc2626;
  font-weight:bold;
}

.date{
  margin-top:8px;
  color:#94a3b8;
  font-size:13px;
}

.actions{
  display:flex;
  gap:10px;
}

.edit-btn{
  border:none;
  background:#2563eb;
  color:white;
  padding:10px 15px;
  border-radius:10px;
}

.delete-btn{
  border:none;
  background:#ef4444;
  color:white;
  padding:10px 15px;
  border-radius:10px;
}
</style>