<script setup>
import { ref } from 'vue'
const tarefas = ref(['Cagar', 'Peidar', 'Invadir predios urbanos', 'Criar máquina no tempo para fazer uma invasão comunista na iugoslávia e iniciar uma revolução bolsonarista. Após isso, iniciar a instauração do six seven na união soviética, assim, instaurando o capitalism dos brainrot no comunismo, criando uma guerra civil intensa, que deixará milhões de mortes, assim, nascendo a união dos guerreiros comunistas que posteriormente invadiriam o brasil no governo de padre Kelmon. Após a revolução, iugoslávia com o seu comunismo e a união capitalista irão iniciar a quinquagésima guerra entre lula e Bolsonaro. ']);
const novaTarefa = ref('');
function addTarefa() {
 if (novaTarefa.value.trim().length >= 5) {
   tarefas.value.push(novaTarefa.value);
 }
 novaTarefa.value = '';
}
function delTarefa (item) {
 let index = tarefas.value.findIndex( (e) => e == (item))
 tarefas.value.splice(index, 1);
}
function ordenar () {
 tarefas.value.sort();
}


</script>


<template>
 <div class="container">
   <h1>Lista de tarefas</h1>
   <input type="text" v-model="novaTarefa">
   <button @click="addTarefa">Add</button>
   <ul>
     <li v-for="tarefa in tarefas" :key="tarefa">
       {{ tarefa }}


       <span>
         <a href="#" @click.prevent="">Edit</a>
         <a href="#" @click.prevent="delTarefa(tarefa)">Delete</a>
       </span>
     </li>
   </ul>
   <button @click="ordenar">Ordenar</button>
  


 </div>
 </template>


<style scoped>


</style>







