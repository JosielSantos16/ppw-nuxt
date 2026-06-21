<template>
  <div class="fundo">
    <div class="container">
      <div class="grid">
        <CartaoMembro 
          nome="Caterine Figuereido"
          foto="./caterine.jpeg" 
          descricao="Estudante de Sistemas de Informação." 
        />
        <CartaoMembro 
          nome="Rayssa Viana"
          foto="./rayssa.jpeg" 
          descricao="Estudante de Sistemas de Informação." 
        />
        <CartaoMembro 
          nome="Josiel Santos"
          foto="/josiel.jpeg" 
          descricao="Estudante de Sistemas de Informação." 
        />
        <CartaoMembro 
          nome="Kellen Viana"
          foto="/kellen.jpeg" 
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
  min-height: 74.7vh; 
  padding: 20px;
}

.grid {
  margin-top: 50px;
  justify-content: center;
  display: flex;
  gap: 20px;
  flex-wrap: wrap; 
}
</style>