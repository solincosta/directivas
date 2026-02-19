<template>
  <main class="estudents-list">
    <!-- <li v-for="estudiante in estudiantes" :key="estudiante.nombre">
        {{ estudiante.nombre }} - {{ estudiante.edad }} años
      </li> -->

      <h1>HOLA MUNDO</h1>

    <article v-for="estudiante in coleccionEstudiante" :key="estudiante.id">
       
       <div class="mayor" v-if="estudiante.edad > 17" v-show="estudiante.sexo == 'F'">
        {{ estudiante.nombre }} - {{ estudiante.edad }} años
       </div>

       <div class="menor" v-else v-show="estudiante.sexo == 'F' || estudiante.sexo == 'M'">
        {{ estudiante.nombre }} - {{ estudiante.edad }} años
       </div>
      
    </article>
    
  </main>
</template>

<script>

export default {
  name: 'App',
  data() {
    return {
      mensaje: 'HOLA MUNDO DESDE VUE',
      coleccionEstudiante: [
        { id: 1, nombre: 'Juan Jose', edad: 17, sexo: 'M' },
        { id: 2, nombre: 'Maria Camila', edad: 22, sexo: 'F' },
        { id: 3, nombre: 'Pedro Luis', edad: 21, sexo: 'M' },
        { id: 4, nombre: 'Luisa Fernan', edad: 16, sexo: 'F' },
        { id: 5, nombre: 'Maria Fernanda', edad: 22, sexo: 'F' },
        { id: 6, nombre: 'Jhoana Andrea', edad: 25, sexo: 'F' },
        { id: 7, nombre: 'Juan Carlos', edad: 30, sexo: 'M' },
        { id: 8, nombre: 'Maria Jose', edad: 16, sexo: 'F' },
        { id: 9, nombre: 'Carlos Andres', edad: 21, sexo: 'M' },
        { id: 10, nombre: 'Ana Maria', edad: 19, sexo: 'F' }
      ]
    };
  },
  components: {
  }
}
</script>

<style>
.estudents-list {
  display: flex;
  flex-direction: column;
  height: fit-content;
  width: 450px;
  gap: 1rem;
  border: solid 1px black;
  font-family: Arial, Helvetica, sans-serif;
  font-size: 2rem;
}

.estudent-item{
  background-color: darkgreen;
  color: white;
}

.mayor{
  background-color: darkgreen;
  color: white;
}

.menor{
  background-color: darkred;
  color: white;
}
</style>
