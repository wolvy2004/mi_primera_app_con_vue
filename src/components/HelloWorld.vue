<script setup>
import { ref } from "vue";

const count = ref(0);
const nombre = ref("");
count.value = 500;
</script>

<template>
  <button @click="count--">-</button>

  <h1>{{ count }}</h1>

  <button @click="count++">+</button>
  <label for="escribir tu nombre">escribir tu nombre</label>
  <input type="text" v-model="nombre" />
  <h3>Hola ¿Comó estas {{ nombre.toUpperCase() }} ?</h3>
</template>
