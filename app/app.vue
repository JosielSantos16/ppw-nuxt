<template>
  <div class="fundo">
    <div class="container">
      <h1>Equipe do Projeto</h1>
      <div class="grid">
        <CartaoMembro 
          nome="Caterine Figuereido"
          foto="/caterine.jpeg" 
          descricao="Estudante de Sistemas de Informação." 
        />
        <CartaoMembro 
          nome="Rayssa Viana"
          foto="/rayssa.jpg" 
          descricao="Estudante de Sistemas de Informação." 
        />
        <CartaoMembro 
          nome="Josiel Santos"
          foto="/josiel.avif" 
          descricao="Estudante de Sistemas de Informação." 
        />
        <CartaoMembro 
          nome="Kellen Viana"
          foto="/Perry.png" 
          descricao="Estudante de Sistemas de Informação." 
        />
      </div>
      
    </div>
  </div>
</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
.fundo {
  background-color: #f3d2c1;
  min-height: 100vh; 
  padding: 20px;
}

.grid {
  display: flex;
  gap: 20px;
  flex-wrap: wrap; 
}
</style>