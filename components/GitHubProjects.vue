<template>
  <div class="github-section">
    <h3>My GitHub Projects</h3>
    
    <div v-if="loading" class="loading">Loading projects...</div>
    
    <div v-else-if="error" class="error">
      Could not load GitHub projects
    </div>
    
    <div v-else class="repo-grid">
      <div v-for="repo in repos" :key="repo.id" class="repo-card">
        <h4>{{ repo.name }}</h4>
        <p>{{ repo.description || 'No description available' }}</p>
        <div class="repo-stats">
          <span>⭐ {{ repo.stargazers_count }}</span>
          <span>🍴 {{ repo.forks_count }}</span>
          <span>📅 {{ new Date(repo.updated_at).toLocaleDateString() }}</span>
        </div>
        
        <!-- Two links: one for code, one for live site -->
        <div class="repo-links">
          <a :href="repo.html_url" target="_blank" class="repo-link">
            📁 View Code
          </a>
          
          <!-- Live website link for Sims website -->
          <a v-if="repo.name === 'sims-website'" 
             href="https://matshidisodibaks.github.io/sims-website/" 
             target="_blank" 
             class="live-link">
            🌐 Live Website
          </a>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const repos = ref(null)
const loading = ref(true)
const error = ref(false)

// GitHub username
const username = 'MatshidisoDibaks' 

onMounted(async () => {
  try {
    // Fetch your repositories, sorted by recently updated
    const response = await fetch(`https://api.github.com/users/${username}/repos?sort=updated&per_page=3`)
    
    if (!response.ok) throw new Error('GitHub API failed')
    
    repos.value = await response.json()
    console.log('GitHub repos:', repos.value) // For debugging
  } catch (err) {
    console.error('GitHub error:', err)
    error.value = true
  } finally {
    loading.value = false
  }
})
</script>

<style scoped>
.github-section {
  margin: 40px 0;
  padding: 20px;
  background: #f6f8fa;
  border-radius: 10px;
}

.repo-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 20px;
  margin-top: 20px;
}

.repo-card {
  border: 1px solid #e1e4e8;
  border-radius: 8px;
  padding: 20px;
  background: white;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
  transition: transform 0.2s;
}

.repo-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0,0,0,0.15);
}

.repo-stats {
  display: flex;
  gap: 15px;
  margin: 10px 0;
  color: #586069;
  font-size: 0.9rem;
  flex-wrap: wrap;
}

.repo-links {
  display: flex;
  gap: 15px;
  margin-top: 15px;
  flex-wrap: wrap;
}

.repo-link, .live-link {
  display: inline-block;
  padding: 8px 16px;
  border-radius: 5px;
  text-decoration: none;
  font-weight: bold;
  transition: background 0.2s;
}

.repo-link {
  background: #f0f0f0;
  color: #0366d6;
}

.repo-link:hover {
  background: #e0e0e0;
  text-decoration: none;
}

.live-link {
  background: #2ea44f;
  color: white;
}

.live-link:hover {
  background: #2c974b;
  text-decoration: none;
}

.loading, .error {
  text-align: center;
  padding: 40px;
  color: #586069;
}
</style>