<template>
  <div class="card">
    <img :src="foto" :alt="nome" class="foto-membro" />
    <h3>{{ nome }}</h3>
    <p class="funcao">{{ funcao }}</p>
    <p class="descricao">{{ descricao }}</p>
  </div>
</template>

<script setup>
defineProps(['nome', 'funcao', 'descricao', 'foto'])
</script>

<style scoped>
.card {
  background: #232946;
  padding: 20px;
  border-radius: 15px;
  text-align: center;
  width: 220px;
  color: white;
}
.foto-membro {
  width: 100px;
  height: 100px;
  border-radius: 50%; /* Foto redonda */
  object-fit: cover;
  border: 3px solid white;
}
.descricao {
  font-size: 0.85em;
  opacity: 0.9;
}
</style>