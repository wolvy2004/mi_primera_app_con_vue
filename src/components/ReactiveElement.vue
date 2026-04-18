<template>
  <h1>Carga de Usuarios</h1>
  <section>
    <form>
      <div class="input_div">
        <label for="">nombre de usuario</label>
        <input
          type="text"
          v-model="user.nombre"
          placeholder="ingrese username"
        />
      </div>
      <div class="input_div">
        <label for="">email</label>
        <input type="email" v-model="user.email" placeholder="ingrese email" />
      </div>
      <div class="input_div">
        <label for=""> password</label>
        <input
          type="password"
          v-model="user.password"
          placeholder="ingrese contraseña"
        />
      </div>
      <div class="input_div">
        <label for=""> Usuario Activo?</label>
        <select v-model="user.activo">
          <option value="S">SI</option>
          <option value="N">NO</option>
        </select>
      </div>
      <div class="input_div">
        <label for="">Rol asignado</label>
        <select v-model="user.rol_id">
          <option v-for="rol in roles" :key="rol.id" :value="rol.id">
            {{ rol.nombre }}
          </option>
        </select>
      </div>
      <div class="input_div">
        <button v-on:click.prevent="submit">enviar</button>
      </div>
    </form>
    <div>
      <table v-if="users.length > 0">
        <tr>
          <th>username</th>
          <th>email</th>
          <th>activo</th>
        </tr>

        <tr v-for="user in users">
          <td>{{ user.nombre }}</td>
          <td>{{ user.email }}</td>
          <td>{{ user.activo }}</td>
        </tr>
      </table>
      <p v-else>Usuarios no encontrados</p>
    </div>
  </section>
</template>
<script setup>
import { reactive, ref } from "vue";

const roles = ref([
  {
    id: 1,
    nombre: "admin",
    activo: true,
  },
  {
    id: 2,
    nombre: "operador",
    activo: true,
  },
  {
    id: 3,
    nombre: "user",
    activo: true,
  },
]);
const user = reactive({
  nombre: "",
  email: "",
  password: "",
  rol_id: null,
  activo: "",
});
const errors = ref();
const users = ref([]);

function limpiarForm() {
  user.activo = "";
  user.email = "";
  user.password = "";
  user.nombre = "";
  user.rol_id = null;
}

function submit() {
  if (
    user.activo &&
    user.email &&
    user.nombre &&
    user.password &&
    user.rol_id
  ) {
    alert(
      ` usuario ${user.nombre} creado con exito\ndatos\nemail ${user.email}\npassword ${user.password}\nactivo ${user.activo}`,
    );
    const new_user = {
      nombre: user.nombre,
      email: user.email,
      activo: user.activo,
      password: user.password,
      rol_id: user.rol_id,
    };
    users.value.push(new_user);
    console.log(users.value);
    limpiarForm();
  } else {
    alert("faltan completar campos");
  }
}
</script>
<style scoped>
h1 {
  font-size: 36px;
  color: #c1c1c1;
}
form {
  height: 100%;
  background-color: #666;
}
section {
  display: grid;
  gap: 30px;
  grid-template-columns: 1fr 1fr;
  margin: 0 auto;
}
.input_div {
  background-color: #c1c1c1;
  display: grid;
  grid-template-columns: 1fr 2fr;
}
.input_div label {
  font-size: 12px;
  text-align: left;
  padding: 10px;
}
.input_div input {
  font-size: 12px;
  padding: 10px;
  border-radius: 8px;
  border: #c1c1c1 solid 1px;
  outline: none;
}
.input_div button {
  width: 100%;
  font-size: 12px;
  color: white;
  background-color: green;
  padding: 10px;
  border-radius: 8px;
  border: #c1c1c1 solid 1px;
  outline: none;
}

div {
  padding: 20px;
  background-color: #c1c1c1;
}
ul {
  list-style: none;
  text-transform: lowercase;
  li {
    text-align: left;
  }
}
table {
  width: 100%;
  background-color: wheat;
  padding: 20px;
}
</style>
