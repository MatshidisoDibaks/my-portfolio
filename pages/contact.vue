<!--Matshidiso Dibakoane u25227506-->

<template>
  <div class="content">
    <h1>Get In Touch</h1>

    <div class="contact-container">
      <transition name="fade">
        <div v-if="showWarning" class="warning-popup">
          ⚠️ Please fill in all the required fields!
        </div>
      </transition>

      <section class="contact-info">
        <h3>Our Contact Details</h3>
        <p>I am an aspiring digital media creator. If my work has inspired you and would like to file in a request (or anything else), I am available during standard South African business hours (08:00 - 17:00 SAST, Monday to Friday) for general inquiries.</p>

        <div class="contact-details-grid">
          <address class="contact-card">
            <h4>Physical Address</h4>
            <p>123 Travel House</p>
            <p>Sandton Drive </p>
            <p>Johannesburg</p>
            <p>2196</p>
          </address>
          <div class="contact-card">
            <h4>General Inquiries</h4>
            <p>Email: matshidisoProjects@gmail.com</p>
          </div>
        </div>
      </section>

      <form 
        name="contact"
        method="POST"
        @submit.prevent="handleSubmit"
        class="contact-form"
      >
        <input type="hidden" name="form-name" value="contact" />
        
        <div class="form-group">
          <label for="name">Name: <span class="pink">*</span></label>
          <input type="text" id="name" name="name" v-model="formData.name" />
        </div>

        <div class="form-group">
          <label for="email">Email: <span class="pink">*</span></label>
          <input type="email" id="email" name="email" v-model="formData.email" />
        </div>

        <div class="form-group">
          <label>Preferred Contact Method: <span class="pink">*</span></label>
          <div class="radio-options">
            <label><input type="radio" name="contact-method" value="email" v-model="formData.contactMethod"> Email</label>
            <label><input type="radio" name="contact-method" value="phone" v-model="formData.contactMethod"> Phone Call</label>
          </div>
        </div>

        <div class="form-group">
          <label for="message">Message: <span class="pink">*</span></label>
          <textarea id="message" name="message" v-model="formData.message" rows="5"></textarea>
        </div>

        <button type="submit" class="submit-btn" :disabled="submitting">
          {{ submitting ? 'Sending...' : 'Send Inquiry' }}
        </button>

        <div v-if="submitted" class="success-message">
          Thank you! Your message has been sent successfully.
        </div>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const formData = ref({
  name: '',
  email: '',
  contactMethod: 'email',
  message: ''
})

const submitting = ref(false)
const submitted = ref(false)
const showWarning = ref(false)

const handleSubmit = async () => {
  // Manual Validation for the nyana pop-up
  if (!formData.value.name || !formData.value.email || !formData.value.message) {
    showWarning.value = true
    setTimeout(() => { showWarning.value = false }, 3000)
    return
  }

  submitting.value = true
  
  // This is the most reliable way to format for Netlify
  const encode = (data) => {
    return Object.keys(data)
      .map(key => encodeURIComponent(key) + "=" + encodeURIComponent(data[key]))
      .join("&")
  }

  try {
    await fetch("/", {
      method: "POST",
      headers: { "Content-Type": "application/x-www-form-urlencoded" },
      body: encode({
        "form-name": "contact",
        ...formData.value
      })
    })
    
    submitted.value = true
    formData.value = { name: '', email: '', contactMethod: 'email', message: '' }
    setTimeout(() => { submitted.value = false }, 5000)
  } catch (error) {
    console.error(error)
    alert("Submission error. Please try again.")
  } finally {
    submitting.value = false
  }
}
</script>

<style scoped>
h1 { 
  text-align: center; 
} 


.warning-popup {
  position: fixed;
  top: 20px;
  left: 50%;
  transform: translateX(-50%);
  background-color: #fff0f3;
  color: #d87093;
  padding: 12px 20px;
  border: 2px solid #ffd1dc;
  border-radius: 8px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.1);
  z-index: 1000;
  font-weight: bold;
}

.fade-enter-active, .fade-leave-active { transition: opacity 0.5s; }
.fade-enter-from, .fade-leave-to { opacity: 0; }

.contact-container{ max-width: 800px;
  margin: 0 auto; 
  padding: 20px; 
}

.contact-info{ text-align: left; 
  background: white; 
  padding: 20px; 
  border: 2px solid #ffd1dc; 
  border-radius: 15px; 
  margin-bottom: 30px; 

}
.contact-details-grid{ 
  display: grid; 
  grid-template-columns: 1fr 1fr; 
  gap: 20px; 
  margin-top: 15px; 
}

.contact-form{ 
  background: white;
  padding: 30px; 
  border-radius: 15px; 
  border: 1px solid #ffdae0; 
}

.form-group{ 
  margin-bottom: 20px; 
  text-align: left; 
}
.pink{ 
  color: #d87093; 
}

.radio-options { 
  display: flex; 
  gap: 20px; 
  margin-top: 
  0px; 
}

.submit-btn{ 
  width: 100%; 
  padding: 15px; 
  background: #ffd1dc;
   border: none; 
  border-radius: 10px; 
  font-weight: bold; 
  cursor: pointer; 

}

.submit-btn:hover:not(:disabled){ 
  background: #ffb6c1; 
}

.submit-btn:disabled{ 
  background: #ccc; 
  cursor: not-allowed; 
}

.success-message{ 
  margin-top: 20px; 
  padding: 15px; 
  background: #d4edda; 
  color: #155724; 
  border-radius: 8px; 
  text-align: center; 
}


</style>