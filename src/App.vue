<script setup>
import { ref, computed, watch } from "vue"

import Header from "./components/Header.vue"
import Stats from "./components/Stats.vue"
import ProductForm from "./components/ProductForm.vue"
import ProductList from "./components/ProductList.vue"
import Swal from "sweetalert2"

const produits = ref(
  JSON.parse(
    localStorage.getItem(
      "products"
    )
  ) || []
)
const recherche = ref("")
const categorieSelectionnee = ref("Toutes")

const produitsFiltres = computed(() => {

  let resultat = produits.value

  if(
    categorieSelectionnee.value !==
    "Toutes"
  ){

    resultat = resultat.filter(
      p =>
        p.categorie ===
        categorieSelectionnee.value
    )

  }

  return resultat.filter(
    p =>
      p.nom
      .toLowerCase()
      .includes(
        recherche.value.toLowerCase()
      )
  )

})

const valeurStock = computed(() => {

  return produits.value.reduce(
    (total, produit) =>

      total +
      (
        Number(produit.prix) *
        Number(produit.quantite)
      ),

    0
  )

})

watch(
  produits,
  () => {

    localStorage.setItem(
      "products",
      JSON.stringify(
        produits.value
      )
    )

  },
  {
    deep:true
  }
)

function ajouterProduit(produit){

  produits.value.push({
    id:Date.now(),
    ...produit,
    date:
      new Date()
      .toLocaleDateString("fr-FR")
  })
    Swal.fire({
    icon:"success",
    title:"Produit ajouté"
  })

}

const total = computed(
  () => produits.value.length
)

function supprimerProduit(id){

  Swal.fire({
    title:"Supprimer ?",
    text:"Cette action est irréversible",
    icon:"warning",
    showCancelButton:true,
    confirmButtonText:"Oui",
    cancelButtonText:"Annuler"
  }).then((result)=>{

    if(result.isConfirmed){

      produits.value =
        produits.value.filter(
          p => p.id !== id
        )

      Swal.fire(
        "Supprimé",
        "Produit supprimé",
        "success"
      )

    }

  })

}

async function modifierProduit(id){

  const produit =
    produits.value.find(
      p => p.id === id
    )

  if(!produit) return

  const { value: formValues } =
    await Swal.fire({

      title:"Modifier le produit",

      html: `
        <input
          id="swal-nom"
          class="swal2-input"
          placeholder="Nom"
          value="${produit.nom}"
        >

        <input
          id="swal-prix"
          class="swal2-input"
          placeholder="Prix"
          value="${produit.prix}"
        >

        <input
          id="swal-quantite"
          class="swal2-input"
          placeholder="Quantité"
          value="${produit.quantite}"
        >
      `,

      focusConfirm:false,

      preConfirm: () => {

        return {
          nom:
            document.getElementById(
              "swal-nom"
            ).value,

          prix:
            document.getElementById(
              "swal-prix"
            ).value,

          quantite:
            document.getElementById(
              "swal-quantite"
            ).value
        }

      }

    })

  if(formValues){

    produit.nom =
      formValues.nom

    produit.prix =
      formValues.prix

    produit.quantite =
      formValues.quantite

    Swal.fire({
      icon:"success",
      title:"Produit modifié"
    })

  }

}
</script>

<template>

  <div class="container">

    <Header />

    <Stats
      :total="total"
      :valeurStock="valeurStock"
    />

    <div class="search-box">

      <input
        v-model="recherche"
        placeholder="Rechercher un produit..."
      />

    </div>

    <div class="filters">

      <button
        @click="
          categorieSelectionnee='Toutes'
        "
      >
        Toutes
      </button>

      <button
        @click="
          categorieSelectionnee='Informatique'
        "
      >
        Informatique
      </button>

      <button
        @click="
          categorieSelectionnee='Téléphone'
        "
      >
        Téléphone
      </button>

      <button
        @click="
          categorieSelectionnee='Accessoire'
        "
      >
        Accessoire
      </button>

    </div>

    <ProductForm
      @addProduct="ajouterProduit"
    />

    <ProductList
      :products="produitsFiltres"
      @deleteProduct="supprimerProduit"
      @editProduct="modifierProduit"
    />

  </div>

</template>