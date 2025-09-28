<script>
export default {
  name: "UsersTable",
  data() {
    return {
      usuarios: [
        { nombre: "Ana", apellido: "González", fechaNacimiento: "1995-06-15", edad: 29 },
        { nombre: "Carlos", apellido: "Pérez", fechaNacimiento: "1988-11-03", edad: 36 },
        { nombre: "María", apellido: "López", fechaNacimiento: "2000-01-20", edad: 25 },
        { nombre: "Tamara", apellido: "Oyanedel", fechaNacimiento: "1989-01-05", edad: 36 },
        { nombre: "Mila", apellido: "Oyanedel", fechaNacimiento: "2023-04-23", edad: 2 },
        { nombre: "Amaru", apellido: "Oyanedel", fechaNacimiento: "2018-01-27", edad: 7 },
        { nombre: "David", apellido: "Hechenleitner", fechaNacimiento: "1981-12-21", edad: 43 },
        { nombre: "Gabriela", apellido: "Arriagada", fechaNacimiento: "1995-08-10", edad: 30 },
      ]
    }
  }
}
</script>

<template>
  <div class="container mt-5">
    <h2 class="mb-4 text-center">Tabla de Usuarios</h2>

    <table class="table table-striped table-bordered shadow-sm">
      <thead class="table-dark">
        <tr>
          <th>Nombre</th>
          <th>Apellido</th>
          <th>Fecha de Nacimiento</th>
          <th>Edad</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(usuario, index) in usuarios" :key="index">
          <td>{{ usuario.nombre }}</td>
          <td>{{ usuario.apellido }}</td>
          <td>{{ usuario.fechaNacimiento }}</td>
          <td>{{ usuario.edad }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>