<script setup>
import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
  <header>
    <nav class="navbar">
      <h2>LO2 Project</h2>
      <div class="links">
        <RouterLink to="/">Home</RouterLink>
        <RouterLink to="/about">About</RouterLink>
        <RouterLink to="/contact">Contact</RouterLink>
        <RouterLink to="/registration">Registration</RouterLink>
      </div>
    </nav>
  </header>

  <main class="content">
    <RouterView />
  </main>
</template>

<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background-color: #f4f4f9;
}

.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background-color: #2c3e50;
  padding: 15px 30px;
  color: white;
}

.navbar h2 {
  margin: 0;
  color: #42b883; /* Vue Green */
}

.links {
  display: flex;
  gap: 20px;
}

.links a {
  color: white;
  text-decoration: none;
  font-size: 16px;
  font-weight: bold;
}

.links a.router-link-exact-active {
  color: #42b883;
  border-bottom: 2px solid #42b883;
}

.content {
  padding: 40px;
}
</style>