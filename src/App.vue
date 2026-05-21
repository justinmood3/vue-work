<template>
  <div class="app-container">
    <header>
      <h1>Job Agency Portal</h1>
      <!-- Requirement 1: Tab Navigation buttons changing currentTab -->
      <nav class="tabs">
        <button 
          :class="{ active: currentTab === 'apply' }" 
          @click="currentTab = 'apply'"
        >
          Applicant Form
        </button>
        <button 
          :class="{ active: currentTab === 'admin' }" 
          @click="currentTab = 'admin'"
        >
          Administrator Dashboard ({{ applications.length }})
        </button>
      </nav>
    </header>

    <main class="content">
      <!-- VIEW 1: Applicant Form Tab -->
      <section v-if="currentTab === 'apply'" class="tab-view">
        <h2>Submit Your Application</h2>
        
        <!-- Requirement 3: Success Message Alert -->
        <div v-if="showSuccessMessage" class="success-banner">
          ✓ Application submitted successfully!
        </div>

        <!-- Requirement 2 & 3: Semantic Controls bound with v-model -->
        <form @submit.prevent="handleSubmit" class="applicant-form">
          <div class="form-group">
            <label>First Name:</label>
            <input type="text" v-model="form.firstName" placeholder="John" required />
          </div>

          <div class="form-group">
            <label>Surname:</label>
            <input type="text" v-model="form.surname" placeholder="Doe" required />
          </div>

          <div class="form-group">
            <label>Date of Birth (DOB):</label>
            <input type="date" v-model="form.dob" required />
          </div>

          <div class="form-group">
            <label>Address:</label>
            <textarea v-model="form.address" rows="3" placeholder="123 Main St, City" required></textarea>
          </div>

          <div class="form-group">
            <label>Phone Number:</label>
            <input type="tel" v-model="form.phone" placeholder="0788000000" required />
          </div>

          <div class="form-group">
            <label>Gender:</label>
            <div class="radio-group">
              <input type="radio" id="male" value="Male" name="gender" v-model="form.gender" required />
              <label for="male">Male</label>

              <input type="radio" id="female" value="Female" name="gender" v-model="form.gender" />
              <label for="female">Female</label>

              <input type="radio" id="other" value="Other" name="gender" v-model="form.gender" />
              <label for="other">Other</label>
            </div>
          </div>

          <div class="form-group">
            <label>National ID:</label>
            <input type="text" v-model="form.nationalId" placeholder="National ID Number" required />
          </div>

          <!-- Requirement 3: Submit Button -->
          <button type="submit" class="btn-submit">Submit Application</button>
        </form>
      </section>

      <!-- VIEW 2: Administrator Dashboard Tab -->
      <section v-if="currentTab === 'admin'" class="tab-view">
        <h2>Submitted Applications Log</h2>

        <!-- Requirement 4: Placeholder when empty -->
        <div v-if="applications.length === 0" class="no-data">
          ⚠️ No applicants yet.
        </div>

        <!-- Requirement 4: Clean Tabular Presentation -->
        <table v-else class="admin-table">
          <thead>
            <tr>
              <th>National ID</th>
              <th>Full Name</th>
              <th>DOB</th>
              <th>Gender</th>
              <th>Phone</th>
              <th>Address</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="(app, index) in applications" :key="index">
              <td><strong>{{ app.nationalId }}</strong></td>
              <td>{{ app.firstName }} {{ app.surname }}</td>
              <td>{{ app.dob }}</td>
              <td>{{ app.gender }}</td>
              <td>{{ app.phone }}</td>
              <td>{{ app.address }}</td>
            </tr>
          </tbody>
        </table>
      </section>
    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue'

// Requirement 1: Reactive state variable for switching tabs
const currentTab = ref('apply')

// Core storage array for applications submitted during the session
const applications = ref([])

// Helper control for flashing success confirmation message
const showSuccessMessage = ref(false)

// Requirement 2 & 3: Master Form schema target structure
const form = ref({
  firstName: '',
  surname: '',
  dob: '',
  address: '',
  phone: '',
  gender: '',
  nationalId: ''
})

// Requirement 3: Action Submission Logic 
const handleSubmit = () => {
  // Save applicant's data by spreading a safe clone copy directly into our runtime storage array
  applications.value.push({ ...form.value })

  // Flash UI Success Message banner
  showSuccessMessage.value = true
  
  // Clear the form elements to prepare state for next incoming applicant
  form.value = {
    firstName: '',
    surname: '',
    dob: '',
    address: '',
    phone: '',
    gender: '',
    nationalId: ''
  }

  // Auto-clear the success notification notice after 4 seconds
  setTimeout(() => {
    showSuccessMessage.value = false
  }, 4000)
}
</script>

<style scoped>
/* Main Structural Framework Layout */
.app-container {
  max-width: 900px;
  margin: 30px auto;
  font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  padding: 0 20px;
}

header {
  text-align: center;
  margin-bottom: 30px;
  border-bottom: 2px solid #eaeaea;
  padding-bottom: 20px;
}

/* Requirement 1 Styles: Navigation Tabs Layout */
.tabs {
  display: flex;
  justify-content: center;
  gap: 15px;
  margin-top: 20px;
}

.tabs button {
  padding: 10px 25px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  border: 1px solid #ccc;
  background-color: #f9f9f9;
  border-radius: 6px;
  transition: all 0.2s ease;
}

.tabs button.active {
  background-color: #007bff;
  color: white;
  border-color: #007bff;
}

/* View Section Style Layout */
.tab-view {
  background: #ffffff;
  padding: 25px;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.05);
}

/* Requirement 2 & 3 Styles: Form Component Groupings */
.applicant-form {
  display: flex;
  flex-direction: column;
  gap: 16px;
  max-width: 500px;
  margin: 0 auto;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.form-group label {
  font-weight: 600;
  color: #333;
}

input[type="text"],
input[type="date"],
input[type="tel"],
textarea {
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 15px;
  width: 100%;
  box-sizing: border-box;
}

.radio-group {
  display: flex;
  gap: 15px;
  align-items: center;
  padding: 5px 0;
}

.radio-group label {
  font-weight: normal;
  margin-left: -10px; /* pull text closer to its checkbox circle element */
  cursor: pointer;
}

.btn-submit {
  background-color: #28a745;
  color: white;
  padding: 12px;
  font-size: 16px;
  font-weight: bold;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  margin-top: 10px;
}

.btn-submit:hover {
  background-color: #218838;
}

/* Success flash alert panel styling */
.success-banner {
  background-color: #d4edda;
  color: #155724;
  padding: 12px;
  border-radius: 4px;
  margin-bottom: 20px;
  text-align: center;
  font-weight: 500;
  border: 1px solid #c3e6cb;
}

/* Requirement 4 Styles: Dashboard Table Layout rendering */
.admin-table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 15px;
}

.admin-table th, .admin-table td {
  padding: 12px;
  text-align: left;
  border-bottom: 1px solid #eee;
}

.admin-table th {
  background-color: #f8f9fa;
  font-weight: 600;
  color: #495057;
}

.admin-table tr:hover {
  background-color: #fdfdfd;
}

.no-data {
  text-align: center;
  padding: 40px;
  color: #777;
  font-style: italic;
  font-size: 16px;
}
</style>