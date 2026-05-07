<script setup lang="ts">
import { ref, computed } from 'vue'

const formData = ref({
  name: '',
  email: ''
})

const submittedData = ref<any[]>([])

const isFormValid = computed(() => {
  return formData.value.name.trim() !== '' && formData.value.email.includes('@')
})

const submitForm = () => {
  if (isFormValid.value) {
    submittedData.value.push({
      id: Date.now(),
      name: formData.value.name,
      email: formData.value.email
    })
    formData.value.name = ''
    formData.value.email = ''
  }
}
</script>

<template>
  <div class="page-container">
    <div class="center-wrapper">
      
      <div class="header-section">
        <h2>User Registration</h2>
        <p>Complete the form below to trigger Vue's reactivity and validation.</p>
      </div>

      <!-- The Form -->
      <div class="card form-card">
        <form @submit.prevent="submitForm">
          <div class="form-group">
            <label>Full Name</label>
            <input 
              type="text" 
              v-model="formData.name" 
              placeholder="e.g. Jane Doe" 
            />
          </div>
          
          <div class="form-group">
            <label>Email Address</label>
            <input 
              type="email" 
              v-model="formData.email" 
              placeholder="jane@example.com" 
            />
            <span class="error-msg" v-if="formData.email && !formData.email.includes('@')">
              Please enter a valid email address.
            </span>
          </div>

          <button type="submit" :disabled="!isFormValid" class="submit-btn">
            Register User
          </button>
        </form>
      </div>

      <!-- The Data (Appears stacked below after submission) -->
      <div class="results-section" v-if="submittedData.length > 0">
        
        <div class="card">
          <h3 class="section-title">Live API Data Table</h3>
          <div class="table-responsive">
            <table class="modern-table">
              <thead>
                <tr>
                  <th>ID</th>
                  <th>Name</th>
                  <th>Email</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="user in submittedData" :key="user.id">
                  <td class="id-col">#{{ user.id.toString().slice(-4) }}</td>
                  <td>{{ user.name }}</td>
                  <td>{{ user.email }}</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
        
        <div class="card code-card">
          <h3 class="section-title">State / JSON Payload</h3>
          <div class="code-block">
            <pre>{{ submittedData }}</pre>
          </div>
        </div>

      </div>
    </div>
  </div>
</template>

<style scoped>
/* Centers the entire block in the middle of the screen */
.page-container {
  display: flex;
  justify-content: center;
  padding: 40px 20px;
  background-color: #f4f4f9;
  min-height: calc(100vh - 70px);
}

.center-wrapper {
  width: 100%;
  max-width: 600px; /* Keeps the form from getting too wide */
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.header-section {
  text-align: center;
  margin-bottom: 10px;
}

.header-section h2 {
  font-size: 32px;
  margin-bottom: 8px;
  color: #1a202c;
}

.header-section p {
  color: #718096;
  font-size: 16px;
  margin: 0;
}

.card {
  background: #ffffff;
  border-radius: 12px;
  padding: 30px;
  box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
  border: 1px solid #e2e8f0;
}

.form-group {
  margin-bottom: 24px;
}

.form-group label {
  display: block;
  font-size: 14px;
  font-weight: 600;
  margin-bottom: 8px;
  color: #4a5568;
}

.form-group input {
  width: 100%;
  padding: 14px 16px;
  border: 1px solid #cbd5e0;
  border-radius: 8px;
  font-size: 16px;
  transition: all 0.2s ease;
  box-sizing: border-box;
  background-color: #f8fafc;
}

.form-group input:focus {
  outline: none;
  border-color: #42b883;
  background-color: #ffffff;
  box-shadow: 0 0 0 3px rgba(66, 184, 131, 0.2);
}

.error-msg {
  color: #e53e3e;
  font-size: 13px;
  margin-top: 8px;
  display: block;
  font-weight: 500;
}

.submit-btn {
  width: 100%;
  background-color: #42b883;
  color: white;
  padding: 16px;
  font-size: 16px;
  font-weight: bold;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: background-color 0.2s, transform 0.1s;
}

.submit-btn:hover:not(:disabled) {
  background-color: #3aa876;
}

.submit-btn:active:not(:disabled) {
  transform: scale(0.98);
}

.submit-btn:disabled {
  background-color: #e2e8f0;
  color: #a0aec0;
  cursor: not-allowed;
}

.results-section {
  display: flex;
  flex-direction: column;
  gap: 24px;
  animation: slideDown 0.4s ease-out;
}

@keyframes slideDown {
  from { opacity: 0; transform: translateY(-10px); }
  to { opacity: 1; transform: translateY(0); }
}

.section-title {
  font-size: 18px;
  margin-top: 0;
  margin-bottom: 16px;
  color: #2d3748;
  border-bottom: 2px solid #edf2f7;
  padding-bottom: 12px;
}

.modern-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 15px;
}

.modern-table th {
  text-align: left;
  padding: 12px;
  background-color: #f7fafc;
  color: #4a5568;
  font-weight: 600;
  border-bottom: 2px solid #e2e8f0;
}

.modern-table td {
  padding: 12px;
  border-bottom: 1px solid #e2e8f0;
  color: #2d3748;
}

.id-col {
  color: #a0aec0 !important;
  font-family: monospace;
}

.code-card {
  background-color: #1a202c;
  border: none;
}

.code-card .section-title {
  color: #e2e8f0;
  border-bottom-color: #2d3748;
}

.code-block {
  overflow-x: auto;
}

.code-block pre {
  margin: 0;
  color: #42b883;
  font-family: 'Courier New', Courier, monospace;
  font-size: 14px;
}
</style>