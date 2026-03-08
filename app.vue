<!--Matshidiso Dibakoane u25227506-->

<script setup lang="ts">
const version = 4
</script>

<template>
  <div>
    <nav class="navbar">
      <a href="/">Homepage</a>
      <a href="/projects"> Projects</a>
      <a href="/contact">Contact-Me</a>   
    </nav>
      <NuxtPage />
  </div>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Open+Sans:wght@400;600;700&display=swap');
body{
  font-family: 'Open Sans', sans-serif;
}

.navbar{
    background-color: #ffc0cb;
    padding: 15px;
    text-align: center;
}

.navbar a {
    margin: 0 20px;
    text-decoration: none;
    color:white;
    font-weight: bold;
    font-size: 1.1rem;
}

.navbar a:hover {
    color: #ff69b4;
}

</style>