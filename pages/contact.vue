<template>
  <div class="content">
    <nav>
      <a href="/">Homepage</a>
      <a href="/projects">Projects</a>
      <a href="/contact">Contact-Me</a>
    </nav>

    <h1>Get In Touch</h1>

    <form 
      method="POST" 
      data-netlify="true"
      name="contact"
      netlify-honeypot="bot-field"
      @submit.prevent="handleSubmit"
      class="contact-form"
    >
      <!-- Hidden inputs required for Netlify Forms -->
      <input type="hidden" name="form-name" value="contact" />
      <p class="hidden">
        <label>
          Don't fill this out if you're human: <input name="bot-field" />
        </label>
      </p>

      <div class="form-group">
        <label for="name">Name:</label>
        <input type="text" id="name" name="name" required v-model="formData.name" />
      </div>

      <div class="form-group">
        <label for="email">Email:</label>
        <input type="email" id="email" name="email" required v-model="formData.email" />
      </div>

      <div class="form-group">
        <label for="message">Message:</label>
        <textarea id="message" name="message" rows="5" required v-model="formData.message"></textarea>
      </div>

      <button type="submit" :disabled="submitting">
        {{ submitting ? 'Sending...' : 'Send Message' }}
      </button>

      <div v-if="submitted" class="success-message">
        Thank you! Your message has been sent successfully.
      </div>
    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const formData = ref({
  name: '',
  email: '',
  message: ''
})

const submitting = ref(false)
const submitted = ref(false)

const handleSubmit = async () => {
  submitting.value = true
  
  // Prepare form data for Netlify
  const formDataToSend = new FormData()
  formDataToSend.append('form-name', 'contact')
  formDataToSend.append('name', formData.value.name)
  formDataToSend.append('email', formData.value.email)
  formDataToSend.append('message', formData.value.message)
  
  try {
    // Submit to Netlify Forms
    await fetch('/', {
      method: 'POST',
      headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
      body: new URLSearchParams(formDataToSend).toString()
    })
    
    // Show success message
    submitted.value = true
    formData.value = { name: '', email: '', message: '' }
    
    // Hide success message after 5 seconds
    setTimeout(() => {
      submitted.value = false
    }, 5000)
  } catch (error) {
    console.error('Form submission error:', error)
    alert('Something went wrong. Please try again.')
  } finally {
    submitting.value = false
  }
}
</script>

<style scoped>
.contact-form {
  max-width: 500px;
  margin: 0 auto;
  padding: 20px;
}

.form-group {
  margin-bottom: 20px;
  text-align: left;
}

.form-group label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
}

.form-group input,
.form-group textarea {
  width: 100%;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 1rem;
}

.form-group input:focus,
.form-group textarea:focus {
  outline: none;
  border-color: #4a90e2;
  box-shadow: 0 0 0 2px rgba(74, 144, 226, 0.2);
}

.hidden {
  display: none;
}

button[type="submit"] {
  background: #4a90e2;
  color: white;
  padding: 12px 30px;
  border: none;
  border-radius: 5px;
  font-size: 1rem;
  cursor: pointer;
  transition: background 0.2s;
  width: 100%;
}

button[type="submit"]:hover:not(:disabled) {
  background: #357abd;
}

button[type="submit"]:disabled {
  background: #cccccc;
  cursor: not-allowed;
}

.success-message {
  margin-top: 20px;
  padding: 15px;
  background: #d4edda;
  color: #155724;
  border: 1px solid #c3e6cb;
  border-radius: 4px;
  text-align: center;
}

nav {
  margin-bottom: 40px;
  text-align: center;
}

nav a {
  margin: 0 15px;
  text-decoration: none;
  color: #333;
}

nav a:hover {
  color: #4a90e2;
}

h1 {
  text-align: center;
  margin-bottom: 40px;
  color: #333;
}
</style>