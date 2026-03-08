<template>
  <div class="art-section">
    <h3>Art Inspiration 🎨</h3>
    
    <!-- Loading State -->
    <div v-if="loading" class="loading">
      <p>Loading beautiful art...</p>
    </div>
    
    <!-- Error State -->
    <div v-else-if="error" class="error">
      <p>Couldn't load art images. Please try again.</p>
      <button @click="fetchArt" class="retry-btn">Try Again</button>
    </div>
    
    <!-- Art Grid -->
    <div v-else class="art-grid">
      <div v-for="photo in photos" :key="photo.id" class="art-card">
        <img :src="photo.urls.small" :alt="photo.alt_description || 'Art image'">
        <div class="art-info">
          <p class="photo-credit">
            Photo by 
            <a :href="photo.user.links.html" target="_blank">
              {{ photo.user.name }}
            </a>
          </p>
        </div>
      </div>
    </div>
    
    <!-- Refresh Button -->
    <button @click="fetchArt" class="refresh-btn" :disabled="loading">
      {{ loading ? 'Loading...' : '🎨 New Art' }}
    </button>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const photos = ref([])
const loading = ref(true)
const error = ref(false)

// 👇 PASTE YOUR UNSPLASH ACCESS KEY HERE
const accessKey = 'qs_0FAVq0p_ihBSGWtqC4TcBLxd0Vr6MrkerkG0wg90'

const fetchArt = async () => {
  loading.value = true
  error.value = false
  
  try {
    const response = await fetch(
      `https://api.unsplash.com/photos/random?count=3&query=art&client_id=${accessKey}`,
      {
        headers: {
          'Authorization': `Client-ID ${accessKey}`
        }
      }
    )
    
    if (!response.ok) throw new Error('Failed to fetch')
    
    photos.value = await response.json()
    console.log('Art loaded:', photos.value)
  } catch (err) {
    console.error('Error:', err)
    error.value = true
  } finally {
    loading.value = false
  }
}

// Load art when component is created
onMounted(() => {
  fetchArt()
})
</script>

<style scoped>
.art-section {
  margin: 40px 0;
  padding: 20px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 15px;
  color: white;
  text-align: center;
}

.art-section h3 {
  font-size: 2rem;
  margin-bottom: 20px;
  text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
}

.art-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 20px;
  margin: 20px 0;
}

.art-card {
  background: white;
  border-radius: 10px;
  overflow: hidden;
  box-shadow: 0 4px 15px rgba(0,0,0,0.2);
  transition: transform 0.3s ease;
}

.art-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 6px 20px rgba(0,0,0,0.3);
}

.art-card img {
  width: 100%;
  height: 200px;
  object-fit: cover;
}

.art-info {
  padding: 15px;
  background: white;
}

.photo-credit {
  margin: 0;
  color: #333;
  font-size: 0.9rem;
}

.photo-credit a {
  color: #667eea;
  text-decoration: none;
  font-weight: bold;
}

.photo-credit a:hover {
  text-decoration: underline;
}

.refresh-btn {
  background: white;
  color: #667eea;
  border: none;
  padding: 12px 30px;
  border-radius: 25px;
  font-size: 1.1rem;
  font-weight: bold;
  cursor: pointer;
  margin-top: 20px;
  transition: all 0.3s ease;
  box-shadow: 0 2px 10px rgba(0,0,0,0.2);
}

.refresh-btn:hover:not(:disabled) {
  background: #f0f0f0;
  transform: scale(1.05);
}

.refresh-btn:disabled {
  background: #ccc;
  cursor: not-allowed;
  color: #666;
}

.loading, .error {
  padding: 40px;
  font-size: 1.2rem;
}

.retry-btn {
  background: #ff6b6b;
  color: white;
  border: none;
  padding: 8px 20px;
  border-radius: 5px;
  cursor: pointer;
  margin-top: 10px;
}

.retry-btn:hover {
  background: #ff5252;
}
</style>