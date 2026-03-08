<!--Matshidiso Dibakoane u25227506-->

<template>
  <div class="art-section">
    <h3>Art Inspiration from Unsplash</h3>
    
    <div v-if="loading">
      <p>Loading beautiful art...</p>
    </div>
    
    <div v-if="error">
      <p>Couldn't load art images. Please try again.</p>
      <button @click="fetchArt" class="btn">Try Again</button>
    </div>
    
    <div v-else class="art-grid">
      <div v-for="photo in photos" :key="photo.id" class="art-card">
        <img :src="photo.urls.small" :alt="photo.alt_description || 'Art image'">
        <div class="art-info">
          <p>
            Photo by 
            <a :href="photo.user.links.html" target="_blank">
              {{ photo.user.name }}
            </a>
          </p>
        </div>
      </div>
    </div>
    
    <button @click="fetchArt" class="btn" :disabled="loading">
      {{ loading ? 'Loading...' : '🎨 Click to load new art' }}
    </button>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const photos = ref([])
const loading = ref(true)
const error = ref(false)

// Using your provided Unsplash Access Key
const accessKey = 'qs_0FAVq0p_ihBSGWtqC4TcBLxd0Vr6MrkerkG0wg90'

const fetchArt = async () => {
  loading.value = true
  error.value = false
  
  try {
    const response = await fetch(
      `https://api.unsplash.com/photos/random?count=3&query=art&client_id=${accessKey}`
    )
    
    if (!response.ok) throw new Error('Failed to fetch')
    
    photos.value = await response.json()
  } catch (err) {
    console.error('Error:', err)
    error.value = true
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  fetchArt()
})
</script>

<style scoped>
.art-section {
  margin: 40px 0;
  padding: 30px;
  background-color: white;
  border: 3px solid #ffd1dc; 
  border-radius: 20px;
  text-align: center;
}

.art-grid {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 20px;
  margin: 20px 0;
}

.art-card {
  background: #fffafb;
  border: 1px solid #eee;
  border-radius: 12px;
  padding: 10px;
  width: 240px;
}

.art-card img {
  width: 100%;
  height: 180px;
  object-fit: cover;
  border-radius: 8px;
  display: block; 
  margin: 0 auto 10px auto;
}

.art-info p {
  font-size: 0.9rem;
  color: #555;
}

.art-info a {
  color: #d87093;
  text-decoration: none;
  font-weight: bold;
}

.btn {
  background-color: #ffd1dc;
  color: #444;
  border: none;
  padding: 12px 25px;
  border-radius: 10px;
  font-weight: bold;
  cursor: pointer;
  transition: background 0.2s;
}

.btn:hover {
  background-color: #ffb6c1;
}

.btn:disabled {
  background-color: #eee;
  cursor: not-allowed;
}
</style>