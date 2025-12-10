<template>
  <div class="container">
    <NuxtRouteAnnouncer />
    <h1>Puter Auth Demo</h1>

    <div class="buttons">
      <button @click="signIn" :disabled="isSignedIn">Sign In</button>
      <button @click="signOut" :disabled="!isSignedIn">Sign Out</button>
      <button @click="getUser" :disabled="!isSignedIn">Get User</button>
    </div>

    <div v-if="user" class="user-info">
      <h3>User Info:</h3>
      <pre>{{ JSON.stringify(user, null, 2) }}</pre>
    </div>

    <footer>
      <a href="https://developer.puter.com" target="_blank">Powered by Puter</a>
    </footer>
  </div>
</template>

<script setup>
import puter from '@heyputer/puter.js'

const isSignedIn = ref(false)
const user = ref(null)

onMounted(() => {
  isSignedIn.value = puter.auth.isSignedIn()
})

async function signIn() {
  try {
    await puter.auth.signIn()
    isSignedIn.value = true
  } catch (err) {
    console.error('Sign in failed:', err)
  }
}

function signOut() {
  puter.auth.signOut()
  isSignedIn.value = false
  user.value = null
}

async function getUser() {
  try {
    const userData = await puter.auth.getUser()
    user.value = userData
  } catch (err) {
    console.error('Get user failed:', err)
  }
}
</script>

<style scoped>
.container {
  max-width: 600px;
  margin: 40px auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

h1 {
  text-align: center;
}

.buttons {
  display: flex;
  gap: 10px;
  justify-content: center;
  margin: 20px 0;
}

button {
  padding: 10px 20px;
  font-size: 16px;
  cursor: pointer;
  border: 1px solid #ccc;
  border-radius: 4px;
  background: #fff;
}

button:hover:not(:disabled) {
  background: #f0f0f0;
}

button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.user-info {
  margin-top: 20px;
  padding: 15px;
  background: #f5f5f5;
  border-radius: 4px;
}

.user-info pre {
  overflow-x: auto;
}

footer {
  margin-top: 40px;
  text-align: center;
}

footer a {
  color: #666;
  text-decoration: none;
}

footer a:hover {
  text-decoration: underline;
}
</style>
