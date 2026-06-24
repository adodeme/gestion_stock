<script setup>
import { ref } from "vue"

const emit = defineEmits([
  "addProduct"
])

const nom = ref("")
const prix = ref("")
const quantite = ref("")
const categorie = ref("")

function ajouter(){

  if(
    !nom.value ||
    !prix.value ||
    !quantite.value ||
    !categorie.value
  ){
    return
  }

  emit("addProduct",{
    nom:nom.value,
    prix:prix.value,
    quantite:quantite.value,
    categorie:categorie.value
  })

  nom.value=""
  prix.value=""
  quantite.value=""
  categorie.value=""
}
</script>

<template>

  <div class="form">

    <input
      v-model="nom"
      placeholder="Nom du produit"
    >

    <input
      v-model="prix"
      type="number"
      placeholder="Prix"
    >

    <input
      v-model="quantite"
      type="number"
      placeholder="Quantité"
    >

    <select v-model="categorie">

      <option
        disabled
        value=""
      >
        Choisissez une catégorie
      </option>

      <option>Informatique</option>
      <option>Téléphone</option>
      <option>Accessoire</option>

    </select>

    <button
      @click="ajouter"
    >
      Ajouter
    </button>

  </div>

</template>

<style scoped>
.form{
  display:grid;
  grid-template-columns:
  repeat(5,1fr);
  gap:15px;
  margin-bottom:30px;
}

button{
  border:none;
  background:#0f172a;
  color:white;
  border-radius:14px;
  min-height:55px;
}

@media(max-width:900px){
  .form{
    grid-template-columns:1fr;
  }
}
</style>