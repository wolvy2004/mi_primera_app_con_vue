<template>
  <form v-on:submit.prevent>
    <label for="">ingresar nueva tarea</label>
    <input type="text" v-model="input_tarea" />
    <button v-on:click="add_tarea">agregar</button>
  </form>
  <div class="list-tareas">
    <h4>Tareas a Realizar</h4>
    <ul>
      <li
        v-for="(tarea, index) in list_tareas"
        :key="index"
        :style="{
          textDecoration: tarea.checked ? 'line-through ' : 'none',
          background: tarea.checked ? 'green ' : 'none',
          color: tarea.checked ? 'white ' : 'black',
        }"
      >
        <span>{{ index + 1 }} - {{ tarea.nombre }}</span>
        <input type="checkbox" v-on:click="checked(index)" />
        <button v-on:click.prevent="delTarea(index)">eliminar</button>
      </li>
    </ul>
    <hr />
    <p v-if="total_tareas">
      tareas realizadas {{ total_tareas_realizadas }} /{{ total_tareas }}
    </p>
    <ProgressBar
      :total="total_tareas"
      :progreso="total_tareas_realizadas"
    ></ProgressBar>
    <h3 v-if="realizadas" class="success">
      Excelente has completados todas las tareas
    </h3>
  </div>
</template>
<script setup>
import { ref, reactive, computed, watch } from "vue";
import ProgressBar from "./ProgressBar.vue";

const input_tarea = ref("");
const list_tareas = ref([]);
const realizadas = ref(false);

function checked(index) {
  list_tareas.value[index].checked = !list_tareas.value[index].checked;
}

const total_tareas = computed(() => list_tareas.value.length);

const total_tareas_realizadas = computed(
  () => list_tareas.value.filter((tarea) => tarea.checked === true).length ?? 0,
);

watch(total_tareas_realizadas, (new_ttal, old_ttal) => {
  console.log(new_ttal);
  if (new_ttal === total_tareas.value && total_tareas.value > 0) {
    realizadas.value = true;
  } else {
    realizadas.value = false;
  }
});

function add_tarea() {
  if (input_tarea.value != "") {
    list_tareas.value.push({ nombre: input_tarea.value, checked: false });
    input_tarea.value = "";
  }
}
function delTarea(id) {
  console.log(id);
  list_tareas.value = list_tareas.value.filter((tarea, index) => index != id);
}
</script>
<style scoped>
form {
  background-color: rgb(206, 205, 205);
  backdrop-filter: blur(60px);
  border: none;
  box-shadow: 0px 10px 10px rgba(#000, #000, #000, 0.5);
  margin: 0 auto;
  width: 50%;
  height: 100px;
  border: 1px solid #333;
  padding: 20px 30px;
  border-radius: 8px;
}
.success {
  color: white;
  background-color: green;
  padding: 5px;
  border-radius: 8px;
}
input {
  height: 20px;
  width: 250px;
  border-radius: 8px;
  padding: 6px;
  outline: 0;
  border: 1px solid #666;
  margin: 20px;
}
p {
  text-align: center;
  font-weight: 600;
}
input[type="checkbox"] {
  height: 20px;
  width: 25px;
  border-radius: 8px;
  padding: 6px;
  outline: 0;
  border: 1px solid #666;
  margin: 20px;
}
li {
  list-style: none;
}
li button {
  padding: 6px;
  letter-spacing: 0;
}

button {
  text-transform: uppercase;
  letter-spacing: 2px;
  background-color: green;
  border: none;
  padding: 10px 15px;
  color: white;
  border-radius: 8px;
}
.list-tareas {
  background-color: #ffffff;
  border-radius: 8px;
  padding: 10px;
  width: 50%;
  margin: 20px auto;
}
</style>
