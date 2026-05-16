<template>
  <div class="login-container">
    <form class="login-form" @submit.prevent="handleLogin">
      <h2>Login</h2>

      <div class="input-group">
        <label>Email</label>
        <input v-model="email" type="email" placeholder="Enter email" required />
      </div>

      <div class="input-group">
        <label>Password</label>
        <input v-model="password" type="password" placeholder="Enter password" required />
      </div>

      <button type="submit">Login</button>

      <p v-if="message" class="message">{{ message }}</p>
    </form>
  </div>
</template>

<script>
export default {
  name: "LoginForm",
  data() {
    return {
      email: "",
      password: "",
      message: ""
    };
  },
  methods: {
    handleLogin() {
      // simple test login logic
      if (this.email === "admin@gmail.com" && this.password === "123456") {
        this.message = "Login successful!";
      } else {
        this.message = "Invalid email or password";
      }
    }
  }
};
</script>

<style scoped>
.login-container {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  background: #f5f5f5;
}

.login-form {
  background: white;
  padding: 30px;
  border-radius: 10px;
  width: 300px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.1);
}

.input-group {
  margin-bottom: 15px;
  display: flex;
  flex-direction: column;
}

input {
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 5px;
}

button {
  width: 100%;
  padding: 10px;
  background: #42b983;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}

button:hover {
  background: #369f6e;
}

.message {
  margin-top: 10px;
  text-align: center;
  font-weight: bold;
}
</style>