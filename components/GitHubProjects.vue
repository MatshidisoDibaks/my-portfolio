<!--Matshidiso Dibakoane u25227506-->
<template>
  <div class="github-section">
    <h3>My GitHub Projects</h3>
    
    <div v-if="loading" class="status">Loading repositories...</div>
    
    <div v-else-if="error" class="status">
      Couldn't load projects right now.
    </div>
    
    <div v-else class="repo-list">
      <div v-for="repo in repos" :key="repo.id">
        <div v-if="repo.name === 'sims-website'" class="repo-card">
          <h4>{{ repo.name }}</h4>
          <p>{{ repo.description || 'A multimedia project created for university.' }}</p>
          
          <div class="repo-links">
            <a :href="repo.html_url" target="_blank" class="code-link"> View Code</a>
            <a href="https://matshidisodibaks.github.io/sims-website/" target="_blank" class="live-link"> Live Site</a>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>

import { ref, onMounted } from 'vue'

const repos = ref([])
const loading = ref(true)
const error = ref(false)
const username = 'MatshidisoDibaks' 

onMounted(async () => {
  try {
    const response = await fetch(`https://api.github.com/users/${username}/repos?sort=updated`)
    if (!response.ok) throw new Error('API Error')
    repos.value = await response.json()
  } catch (err) {
    error.value = true
  } finally {
    loading.value = false
  }
})
</script>

<style scoped>
.github-section{
  margin-top: 30px;
  padding: 20px;
  background-color: white;
  border: 2px solid #ffd1dc;
  border-radius: 15px;
}

.repo-list{
  display: flex;
  justify-content: center;
}

.repo-card{
  padding: 20px;
  border: 1px solid #ffdae0;
  border-radius: 10px;
  background: #fffafb;
  max-width: 400px;
}

.repo-card h4{
  margin-top: 0;
  color: #d87093;
  text-transform: capitalize;
}

.repo-links{
  display: flex;
  gap: 10px;
  justify-content: center;
  margin-top: 15px;
}

.code-link, .live-link{
  text-decoration: none;
  font-size: 0.9rem;
  font-weight: bold;
  padding: 8px 12px;
  border-radius: 8px;
}

.code-link {
  background: #eee;
  color: #555;
}

.live-link{
  background: #ffd1dc;
  color: #444;
}

.status{
  padding: 20px;
  font-style: italic;
  color: #888;
}
</style>