<template>
  <div class="sobre-container">
    <h1>Sobre o nosso projeto</h1>
    
    <section>
      <h2>O que é o Nuxt?</h2>
      <p>O Nuxt é um meta-framework baseado em Vue.js que organiza aplicações web de forma eficiente, facilitando o roteamento e a estrutura de componentes[cite: 37, 42].</p>
    </section>

    <section>
      <h2>Por que escolhemos esta tecnologia?</h2>
      <ul>
        <li><strong>Componentização:</strong> Facilita o reuso de partes da interface[cite: 17].</li>
        <li><strong>Estrutura:</strong> Organiza automaticamente rotas e pastas.</li>
        <li><strong>Produtividade:</strong> Otimiza o desenvolvimento e a manutenção do site[cite: 66].</li>
      </ul>
    </section>

    <NuxtLink to="/" class="botao-voltar">Voltar para a Home</NuxtLink>
  </div>
</template>

<style scoped>
.sobre-container {
  padding: 40px;
  max-width: 800px;
  margin: 0 auto;
  font-family: sans-serif;
  line-height: 1.6;
}
h1 { color: #35495e; }
section { margin-bottom: 20px; }
.botao-voltar {
  display: inline-block;
  margin-top: 20px;
  padding: 10px 20px;
  background-color: #42b883;
  color: white;
  text-decoration: none;
  border-radius: 5px;
}
</style>