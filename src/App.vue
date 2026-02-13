<template>
  <div class="container">
    <div class="form-wrapper">
      <h1>Intake Form</h1>
      <form @submit.prevent="submitForm">
        <div class="form-group">
          <label for="firstName">First Name:</label>
          <input
            id="firstName"
            v-model="formData.firstName"
            type="text"
            placeholder="Enter your first name"
            required
          />
        </div>

        <div class="form-group">
          <label for="surname">Surname:</label>
          <input
            id="surname"
            v-model="formData.surname"
            type="text"
            placeholder="Enter your surname"
            required
          />
        </div>

        <div class="form-group">
          <label for="age">Age:</label>
          <input
            id="age"
            v-model.number="formData.age"
            type="number"
            placeholder="Enter your age"
            min="0"
            max="150"
            required
          />
        </div>

        <button type="submit" class="btn-submit">Submit</button>
      </form>

      <div v-if="submitted" class="success-message">
        <p><strong>Form Submitted Successfully!</strong></p>
        <p>First Name: {{ formData.firstName }}</p>
        <p>Surname: {{ formData.surname }}</p>
        <p>Age: {{ formData.age }}</p>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      formData: {
        firstName: '',
        surname: '',
        age: ''
      },
      submitted: false
    }
  },
  methods: {
    submitForm() {
      this.submitted = true
      console.log('Form Data:', this.formData)
      
      // Reset the form after 3 seconds
      setTimeout(() => {
        this.resetForm()
      }, 3000)
    },
    resetForm() {
      this.formData = {
        firstName: '',
        surname: '',
        age: ''
      }
      this.submitted = false
    }
  }
}
</script>

<style scoped>
.container {
  width: 100%;
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
}

.form-wrapper {
  background: white;
  border-radius: 10px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
  padding: 40px;
  max-width: 400px;
  width: 100%;
}

h1 {
  text-align: center;
  color: #333;
  margin-bottom: 30px;
  font-size: 28px;
}

.form-group {
  margin-bottom: 20px;
}

label {
  display: block;
  margin-bottom: 8px;
  color: #555;
  font-weight: 500;
  font-size: 14px;
}

input {
  width: 100%;
  padding: 12px;
  border: 2px solid #e0e0e0;
  border-radius: 5px;
  font-size: 14px;
  transition: border-color 0.3s ease;
}

input:focus {
  outline: none;
  border-color: #667eea;
}

.btn-submit {
  width: 100%;
  padding: 12px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 5px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  margin-top: 20px;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.btn-submit:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 20px rgba(102, 126, 234, 0.4);
}

.btn-submit:active {
  transform: translateY(0);
}

.success-message {
  background: #e8f5e9;
  border-left: 4px solid #4caf50;
  padding: 16px;
  border-radius: 5px;
  margin-top: 30px;
  text-align: center;
}

.success-message p {
  color: #2e7d32;
  margin: 8px 0;
  font-size: 14px;
}

.success-message p:first-child {
  font-size: 16px;
  margin-bottom: 15px;
}
</style>
