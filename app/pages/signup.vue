<template>
  <div id="app">
    <!-- Background with subtle pattern -->
    <div class="page-background">
      <div class="background-pattern"></div>

      <!-- Main Container -->
      <div class="auth-container">
        <!-- Sign In Card (shown by default) -->
        <div v-if="showSignIn" class="auth-card">
          <!-- Back to Website Link -->
          <div class="back-link">
            <button @click="goBack" class="back-button">
              <svg class="back-icon" viewBox="0 0 24 24" width="16" height="16">
                <path
                  d="M19 12H5M12 19l-7-7 7-7"
                  stroke="currentColor"
                  stroke-width="2"
                  fill="none"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                />
              </svg>
              Back to Website
            </button>
          </div>
          <div class="auth-header">
            <h1>Welcome Back</h1>
            <p>Sign in to manage appointments</p>
          </div>

          <!-- Sign In Form -->
          <form @submit.prevent="handleSignIn" class="auth-form">
            <div class="form-group">
              <label for="email" class="form-label">Email</label>
              <input
                type="email"
                id="email"
                v-model="signInForm.email"
                placeholder="Enter your email"
                class="form-input"
                required
                :class="{ error: errors.email }"
              />
              <span v-if="errors.email" class="error-message">{{
                errors.email
              }}</span>
            </div>

            <div class="form-group">
              <label for="password" class="form-label">Password</label>
              <div class="password-input-container">
                <input
                  :type="showPassword ? 'text' : 'password'"
                  id="password"
                  v-model="signInForm.password"
                  placeholder="Enter your password"
                  class="form-input"
                  required
                  :class="{ error: errors.password }"
                />
                <button
                  type="button"
                  @click="togglePassword"
                  class="password-toggle"
                  aria-label="Toggle password visibility"
                >
                  <svg
                    v-if="!showPassword"
                    viewBox="0 0 24 24"
                    width="20"
                    height="20"
                  >
                    <path
                      d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"
                      stroke="currentColor"
                      stroke-width="2"
                      fill="none"
                    />
                    <circle
                      cx="12"
                      cy="12"
                      r="3"
                      stroke="currentColor"
                      stroke-width="2"
                      fill="none"
                    />
                  </svg>
                  <svg v-else viewBox="0 0 24 24" width="20" height="20">
                    <path
                      d="m1 1 22 22M6.713 6.713a9.98 9.98 0 0 0-4.596 5.287 9.98 9.98 0 0 0 4.596 5.287M14.12 14.12a3 3 0 1 1-4.24-4.24M9.879 9.879a3 3 0 0 0 4.242 4.242"
                      stroke="currentColor"
                      stroke-width="2"
                      fill="none"
                      stroke-linecap="round"
                      stroke-linejoin="round"
                    />
                  </svg>
                </button>
              </div>
              <span v-if="errors.password" class="error-message">{{
                errors.password
              }}</span>
            </div>

            <!-- Additional Options -->
            <div class="form-options">
              <label class="checkbox-container">
                <input type="checkbox" v-model="signInForm.rememberMe" />
                <span class="checkmark"></span>
                Remember me
              </label>
              <a
                href="#"
                @click.prevent="showForgotPassword"
                class="forgot-password"
              >
                Forgot password?
              </a>
            </div>

            <!-- Sign In Button -->
            <button
              type="submit"
              class="auth-button"
              :disabled="isLoading"
              :class="{ loading: isLoading }"
            >
              <span v-if="!isLoading">Sign In</span>
              <span v-else class="loading-spinner">
                <svg class="spinner" viewBox="0 0 24 24">
                  <circle
                    cx="12"
                    cy="12"
                    r="10"
                    stroke="currentColor"
                    stroke-width="2"
                    fill="none"
                    stroke-dasharray="60"
                    stroke-dashoffset="60"
                  />
                </svg>
                Signing In...
              </span>
            </button>

            <!-- Sign Up Link -->
            <div class="auth-link">
              <span>Don't have an account? </span>
              <a href="#" @click.prevent="toggleAuthForm" class="link-text"
                >Sign up here</a
              >
            </div>
          </form>

          <!-- Social Sign In Options -->
          <div class="social-auth">
            <div class="divider">
              <span>or continue with</span>
            </div>

            <div class="social-buttons">
              <button @click="signInWithGoogle" class="social-button google">
                <svg class="social-icon" viewBox="0 0 24 24">
                  <path
                    d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92c-.26 1.37-1.04 2.53-2.21 3.31v2.77h3.57c2.08-1.92 3.28-4.74 3.28-8.09z"
                    fill="#4285F4"
                  />
                  <path
                    d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.06-3.71 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84C3.99 20.53 7.7 23 12 23z"
                    fill="#34A853"
                  />
                  <path
                    d="M5.84 14.09c-.22-.66-.35-1.36-.35-2.09s.13-1.43.35-2.09V7.07H2.18C1.43 8.55 1 10.22 1 12s.43 3.45 1.18 4.93l2.85-2.22.81-.62z"
                    fill="#FBBC05"
                  />
                  <path
                    d="M12 5.38c1.62 0 3.06.56 4.21 1.64l3.15-3.15C17.45 2.09 14.97 1 12 1 7.7 1 3.99 3.47 2.18 7.07l3.66 2.84c.87-2.6 3.3-4.53 6.16-4.53z"
                    fill="#EA4335"
                  />
                </svg>
                Google
              </button>

              <button @click="signInWithApple" class="social-button apple">
                <svg class="social-icon" viewBox="0 0 24 24">
                  <path
                    d="M18.71 19.5c-.83 1.24-1.71 2.45-3.05 2.47-1.34.03-1.77-.79-3.29-.79-1.53 0-2 .77-3.27.82-1.31.05-2.3-1.32-3.14-2.53C4.25 17 2.94 12.45 4.7 9.39c.87-1.52 2.43-2.48 4.12-2.51 1.28-.02 2.5.87 3.29.87.78 0 2.26-1.07 3.81-.91.65.03 2.47.26 3.64 1.98-.09.06-2.17 1.28-2.15 3.81.03 3.02 2.65 4.03 2.68 4.04-.03.07-.42 1.44-1.38 2.83M13 3.5c.73-.83 1.94-1.46 2.94-1.5.13 1.17-.34 2.35-1.04 3.19-.69.85-1.83 1.51-2.95 1.42-.15-1.15.41-2.35 1.05-3.11z"
                    fill="currentColor"
                  />
                </svg>
                Apple
              </button>
            </div>
          </div>
        </div>

        <!-- Sign Up Card (shown when toggled) -->
        <div v-else class="auth-card">
          <div class="auth-header">
            <h1>Join GlowTime</h1>
            <p>Start your wellness journey</p>
          </div>

          <!-- Sign Up Form -->
          <form @submit.prevent="handleSignUp" class="auth-form">
            <div class="form-row">
              <div class="form-group">
                <label for="first-name" class="form-label">First Name</label>
                <input
                  type="text"
                  id="first-name"
                  v-model="signUpForm.firstName"
                  placeholder="John"
                  class="form-input"
                  required
                  :class="{ error: errors.firstName }"
                />
                <span v-if="errors.firstName" class="error-message">{{
                  errors.firstName
                }}</span>
              </div>
              <div class="form-group">
                <label for="last-name" class="form-label">Last Name</label>
                <input
                  type="text"
                  id="last-name"
                  v-model="signUpForm.lastName"
                  placeholder="Doe"
                  class="form-input"
                  required
                  :class="{ error: errors.lastName }"
                />
                <span v-if="errors.lastName" class="error-message">{{
                  errors.lastName
                }}</span>
              </div>
            </div>

            <div class="form-group">
              <label for="signup-email" class="form-label">Email</label>
              <input
                type="email"
                id="signup-email"
                v-model="signUpForm.email"
                placeholder="john@example.com"
                class="form-input"
                required
                :class="{ error: errors.email }"
              />
              <span v-if="errors.email" class="error-message">{{
                errors.email
              }}</span>
            </div>

            <div class="form-group">
              <label for="phone" class="form-label">Phone Number</label>
              <input
                type="tel"
                id="phone"
                v-model="signUpForm.phone"
                placeholder="+1 (555) 123-4567"
                class="form-input"
                :class="{ error: errors.phone }"
              />
              <span v-if="errors.phone" class="error-message">{{
                errors.phone
              }}</span>
            </div>

            <div class="form-group">
              <label for="signup-password" class="form-label">Password</label>
              <div class="password-input-container">
                <input
                  :type="showSignUpPassword ? 'text' : 'password'"
                  id="signup-password"
                  v-model="signUpForm.password"
                  placeholder="Create a password"
                  class="form-input"
                  required
                  :class="{ error: errors.password }"
                />
                <button
                  type="button"
                  @click="toggleSignUpPassword"
                  class="password-toggle"
                  aria-label="Toggle password visibility"
                >
                  <svg
                    v-if="!showSignUpPassword"
                    viewBox="0 0 24 24"
                    width="20"
                    height="20"
                  >
                    <path
                      d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"
                      stroke="currentColor"
                      stroke-width="2"
                      fill="none"
                    />
                    <circle
                      cx="12"
                      cy="12"
                      r="3"
                      stroke="currentColor"
                      stroke-width="2"
                      fill="none"
                    />
                  </svg>
                  <svg v-else viewBox="0 0 24 24" width="20" height="20">
                    <path
                      d="m1 1 22 22M6.713 6.713a9.98 9.98 0 0 0-4.596 5.287 9.98 9.98 0 0 0 4.596 5.287M14.12 14.12a3 3 0 1 1-4.24-4.24M9.879 9.879a3 3 0 0 0 4.242 4.242"
                      stroke="currentColor"
                      stroke-width="2"
                      fill="none"
                      stroke-linecap="round"
                      stroke-linejoin="round"
                    />
                  </svg>
                </button>
              </div>
              <span v-if="errors.password" class="error-message">{{
                errors.password
              }}</span>
            </div>

            <div class="form-group">
              <label for="confirm-password" class="form-label"
                >Confirm Password</label
              >
              <div class="password-input-container">
                <input
                  :type="showConfirmPassword ? 'text' : 'password'"
                  id="confirm-password"
                  v-model="signUpForm.confirmPassword"
                  placeholder="Confirm your password"
                  class="form-input"
                  required
                  :class="{ error: errors.confirmPassword }"
                />
                <button
                  type="button"
                  @click="toggleConfirmPassword"
                  class="password-toggle"
                  aria-label="Toggle password visibility"
                >
                  <svg
                    v-if="!showConfirmPassword"
                    viewBox="0 0 24 24"
                    width="20"
                    height="20"
                  >
                    <path
                      d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"
                      stroke="currentColor"
                      stroke-width="2"
                      fill="none"
                    />
                    <circle
                      cx="12"
                      cy="12"
                      r="3"
                      stroke="currentColor"
                      stroke-width="2"
                      fill="none"
                    />
                  </svg>
                  <svg v-else viewBox="0 0 24 24" width="20" height="20">
                    <path
                      d="m1 1 22 22M6.713 6.713a9.98 9.98 0 0 0-4.596 5.287 9.98 9.98 0 0 0 4.596 5.287M14.12 14.12a3 3 0 1 1-4.24-4.24M9.879 9.879a3 3 0 0 0 4.242 4.242"
                      stroke="currentColor"
                      stroke-width="2"
                      fill="none"
                      stroke-linecap="round"
                      stroke-linejoin="round"
                    />
                  </svg>
                </button>
              </div>
              <span v-if="errors.confirmPassword" class="error-message">{{
                errors.confirmPassword
              }}</span>
            </div>

            <!-- Sign Up Button -->
            <button
              type="submit"
              class="auth-button"
              :disabled="isLoading"
              :class="{ loading: isLoading }"
            >
              <span v-if="!isLoading">Create Account</span>
              <span v-else class="loading-spinner">
                <svg class="spinner" viewBox="0 0 24 24">
                  <circle
                    cx="12"
                    cy="12"
                    r="10"
                    stroke="currentColor"
                    stroke-width="2"
                    fill="none"
                    stroke-dasharray="60"
                    stroke-dashoffset="60"
                  />
                </svg>
                Creating Account...
              </span>
            </button>

            <!-- Sign In Link -->
            <div class="auth-link">
              <span>Already have an account? </span>
              <a href="#" @click.prevent="toggleAuthForm" class="link-text"
                >Sign in here</a
              >
            </div>
          </form>
        </div>
      </div>
    </div>

    <!-- Success Modal -->
    <div
      v-if="showSuccessModal"
      class="modal-overlay"
      @click="closeSuccessModal"
    >
      <div class="modal-content success-modal" @click.stop>
        <div class="success-icon">
          <svg viewBox="0 0 24 24" width="48" height="48">
            <path
              d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"
              stroke="#2c5530"
              stroke-width="2"
              fill="none"
            />
          </svg>
        </div>
        <h3>{{ successModalTitle }}</h3>
        <p>{{ successModalMessage }}</p>
        <button @click="closeSuccessModal" class="modal-button">
          Continue
        </button>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, reactive, onMounted } from 'vue'

export default {
  name: 'AuthForm',
  setup() {
    // Reactive state
    const showSignIn = ref(true)
    const isLoading = ref(false)
    const showPassword = ref(false)
    const showSignUpPassword = ref(false)
    const showConfirmPassword = ref(false)
    const showSuccessModal = ref(false)
    const successModalTitle = ref('')
    const successModalMessage = ref('')
    const users = ref([])

    // Form data
    const signInForm = reactive({
      email: '',
      password: '',
      rememberMe: false
    })

    const signUpForm = reactive({
      firstName: '',
      lastName: '',
      email: '',
      phone: '',
      password: '',
      confirmPassword: ''
    })

    const errors = reactive({
      email: '',
      password: '',
      firstName: '',
      lastName: '',
      phone: '',
      confirmPassword: ''
    })

    // Load users data on mount
    onMounted(async () => {
      try {
        const response = await fetch('/glowtime.json')
        const data = await response.json()
        users.value = data.users || []
      } catch (error) {
        console.error('Error loading users data:', error)
        users.value = []
      }
    })

    // Validation functions
    const validateSignInForm = () => {
      errors.email = ''
      errors.password = ''

      if (!signInForm.email) {
        errors.email = 'Email is required'
        return false
      }

      if (!/\S+@\S+\.\S+/.test(signInForm.email)) {
        errors.email = 'Please enter a valid email address'
        return false
      }

      if (!signInForm.password) {
        errors.password = 'Password is required'
        return false
      }

      if (signInForm.password.length < 6) {
        errors.password = 'Password must be at least 6 characters'
        return false
      }

      return true
    }

    const validateSignUpForm = () => {
      // Reset all errors
      Object.keys(errors).forEach(key => {
        errors[key] = ''
      })

      let isValid = true

      if (!signUpForm.firstName.trim()) {
        errors.firstName = 'First name is required'
        isValid = false
      }

      if (!signUpForm.lastName.trim()) {
        errors.lastName = 'Last name is required'
        isValid = false
      }

      if (!signUpForm.email) {
        errors.email = 'Email is required'
        isValid = false
      } else if (!/\S+@\S+\.\S+/.test(signUpForm.email)) {
        errors.email = 'Please enter a valid email address'
        isValid = false
      } else {
        // Check if email already exists
        const existingUser = users.value.find(user => user.email.toLowerCase() === signUpForm.email.toLowerCase())
        if (existingUser) {
          errors.email = 'This email is already registered'
          isValid = false
        }
      }

      if (!signUpForm.password) {
        errors.password = 'Password is required'
        isValid = false
      } else if (signUpForm.password.length < 6) {
        errors.password = 'Password must be at least 6 characters'
        isValid = false
      }

      if (!signUpForm.confirmPassword) {
        errors.confirmPassword = 'Please confirm your password'
        isValid = false
      } else if (signUpForm.password !== signUpForm.confirmPassword) {
        errors.confirmPassword = 'Passwords do not match'
        isValid = false
      }

      return isValid
    }

    // Auth handlers
    const handleSignIn = async () => {
      if (!validateSignInForm()) return

      isLoading.value = true

      try {
        // Simulate API call delay
        await new Promise(resolve => setTimeout(resolve, 1500))

        // Check credentials against JSON data
        const user = users.value.find(user => 
          user.email.toLowerCase() === signInForm.email.toLowerCase() &&
          user.password === signInForm.password
        )

        if (user) {
          // Store user session (in a real app, use proper session management)
          if (signInForm.rememberMe) {
            localStorage.setItem('glowtimeUser', JSON.stringify({
              id: user.id,
              email: user.email,
              firstName: user.firstName,
              lastName: user.lastName
            }))
          }

          // Show success modal
          successModalTitle.value = `Welcome Back, ${user.firstName}!`
          successModalMessage.value = 'You have successfully signed in to your GlowTime account.'
          showSuccessModal.value = true

          // Reset form
          signInForm.email = ''
          signInForm.password = ''
          signInForm.rememberMe = false
        } else {
          errors.password = 'Invalid email or password'
        }
      } catch (error) {
        console.error('Sign in failed:', error)
        errors.password = 'Sign in failed. Please try again.'
      } finally {
        isLoading.value = false
      }
    }

    const handleSignUp = async () => {
      if (!validateSignUpForm()) return

      isLoading.value = true

      try {
        // Simulate API call delay
        await new Promise(resolve => setTimeout(resolve, 1500))

        // Create new user object
        const newUser = {
          id: Date.now(), // Simple ID generation (use UUID in production)
          firstName: signUpForm.firstName.trim(),
          lastName: signUpForm.lastName.trim(),
          email: signUpForm.email.toLowerCase(),
          phone: signUpForm.phone.trim(),
          password: signUpForm.password,
          createdAt: new Date().toISOString(),
          bookings: []
        }

        // Show success modal
        successModalTitle.value = `Welcome to GlowTime, ${newUser.firstName}!`
        successModalMessage.value = 'Your account has been successfully created. You can now sign in to book appointments.'
        showSuccessModal.value = true

        // Reset form
        Object.keys(signUpForm).forEach(key => {
          signUpForm[key] = ''
        })

        // Switch back to sign in form
        showSignIn.value = true
      } catch (error) {
        console.error('Sign up failed:', error)
        errors.email = 'Registration failed. Please try again.'
      } finally {
        isLoading.value = false
      }
    }

    // Toggle functions
    const togglePassword = () => {
      showPassword.value = !showPassword.value
    }

    const toggleSignUpPassword = () => {
      showSignUpPassword.value = !showSignUpPassword.value
    }

    const toggleConfirmPassword = () => {
      showConfirmPassword.value = !showConfirmPassword.value
    }

    const toggleAuthForm = () => {
      showSignIn.value = !showSignIn.value
      // Reset errors when switching forms
      Object.keys(errors).forEach(key => {
        errors[key] = ''
      })
    }

    // Navigation functions
    const goBack = () => {
      console.log('Navigating back to website')
      window.history.back()
    }

    const showForgotPassword = () => {
      console.log('Navigating to forgot password page')
      // In a real app, implement forgot password functionality
      alert('Forgot password functionality would be implemented here')
    }

    const signInWithGoogle = () => {
      console.log('Signing in with Google')
      alert('Google sign-in would be implemented here')
    }

    const signInWithApple = () => {
      console.log('Signing in with Apple')
      alert('Apple sign-in would be implemented here')
    }

    const closeSuccessModal = () => {
      showSuccessModal.value = false
    }

    return {
      showSignIn,
      isLoading,
      showPassword,
      showSignUpPassword,
      showConfirmPassword,
      showSuccessModal,
      successModalTitle,
      successModalMessage,
      signInForm,
      signUpForm,
      errors,
      users,
      handleSignIn,
      handleSignUp,
      togglePassword,
      toggleSignUpPassword,
      toggleConfirmPassword,
      toggleAuthForm,
      goBack,
      showForgotPassword,
      signInWithGoogle,
      signInWithApple,
      closeSuccessModal
    }
  }
}
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

#app {
  background: var(--background);
  font-family: system-ui, -apple-system, sans-serif;
}

.auth-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  min-height: 100vh;
  padding: 2rem;
  position: relative;
  z-index: 1;
}

.back-link {
  align-self: flex-start;
  margin-bottom: 2rem;
  max-width: 1200px;
  width: 100%;
}

.back-button {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  background: none;
  border: none;
  color: var(--greyish);
  font-size: 0.9rem;
  cursor: pointer;
  padding: 0.5rem 0;
  transition: all 0.3s ease;
}

.back-button:hover {
  color: var(--greyish);
  transform: translateX(-2px);
}

.back-icon {
  transition: transform 0.3s ease;
}

.back-button:hover .back-icon {
  transform: translateX(-2px);
}

.auth-card {
  background: var(--cards);
  border-radius: 20px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.1);
  padding: 3rem;
  width: 100%;
  max-width: 450px;
  margin: auto 0;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.2);
}

.auth-header {
  text-align: center;
  margin-bottom: 2.5rem;
}

.auth-header h1 {
  font-size: 2rem;
  font-weight: 700;
  color: var(--green);
  margin-bottom: 0.5rem;
}

.auth-header p {
  color: var(--greyish);
  font-size: 1rem;
  line-height: 1.5;
}

.auth-form {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
  width: 100%;
}

.form-row .form-input {
  width: 100%;
  box-sizing: border-box;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  width: 100%;
}

.form-label {
  font-weight: 600;
  color: var(--dark);
  font-size: 0.9rem;
}

.form-input {
  padding: 1rem;
  border: 2px solid var(--grey);
  border-radius: 12px;
  font-size: 1rem;
  transition: all 0.3s ease;
  background: var(--card);
}

.form-input:focus {
  outline: none;
  border-color: var(--green);
  background: var(--card);
  transform: translateY(-1px);
  box-shadow: 0 8px 25px rgba(44, 85, 48, 0.15);
}

.form-input::placeholder {
  color: var(--greyish);
}

.form-input.error {
  border-color: var(--red);
  background: var(--card);
}

.password-input-container {
  position: relative;
}

.password-toggle {
  position: absolute;
  right: 1rem;
  top: 50%;
  transform: translateY(-50%);
  background: none;
  border: none;
  color: var(--greyish);
  cursor: pointer;
  padding: 0.25rem;
  border-radius: 4px;
  transition: all 0.3s ease;
}

.password-toggle:hover {
  color: var(--green-glow);
  background: rgba(44, 85, 48, 0.1);
}

.error-message {
  color: var(--red);
  font-size: 0.8rem;
  margin-top: 0.25rem;
}

.form-options {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin: 0.5rem 0;
}

.checkbox-container {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.9rem;
  color: var(--greyish);
  cursor: pointer;
  user-select: none;
}

.checkbox-container input[type="checkbox"] {
  display: none;
}

.checkmark {
  width: 18px;
  height: 18px;
  border: 2px solid var(--greyish);
  border-radius: 4px;
  position: relative;
  transition: all 0.3s ease;
}

.checkbox-container input[type="checkbox"]:checked + .checkmark {
  background: var(--green);
  border-color: var(--green-glow);
}

.checkbox-container input[type="checkbox"]:checked + .checkmark::after {
  content: "";
  position: absolute;
  left: 5px;
  top: 2px;
  width: 4px;
  height: 8px;
  border: solid var(--card);
  border-width: 0 2px 2px 0;
  transform: rotate(45deg);
}

.forgot-password {
  color: var(--green);
  text-decoration: none;
  font-size: 0.9rem;
  font-weight: 500;
  transition: all 0.3s ease;
}

.forgot-password:hover {
  color: var(--green-glow);
  text-decoration: underline;
}

.auth-button {
  background: var(--greens);
  color: var(--card);
  border: none;
  padding: 1rem;
  border-radius: 12px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
  margin-top: 1rem;
}

.auth-button:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 10px 30px rgba(44, 85, 48, 0.3);
}

.auth-button:active:not(:disabled) {
  transform: translateY(0);
}

.auth-button:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

.loading-spinner {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
}

.spinner {
  width: 20px;
  height: 20px;
  animation: spin 1s linear infinite;
}

.spinner circle {
  animation: dash 1.5s ease-in-out infinite;
}

@keyframes spin {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}

@keyframes dash {
  0% {
    stroke-dasharray: 0, 60;
  }
  50% {
    stroke-dasharray: 30, 60;
  }
  100% {
    stroke-dasharray: 60, 60;
  }
}

.auth-link {
  text-align: center;
  color: var(--greyish);
  font-size: 0.9rem;
  margin-top: 1rem;
}

.link-text {
  color: var(--green);
  text-decoration: none;
  font-weight: 600;
  transition: all 0.3s ease;
}

.link-text:hover {
  color: var(--green-glow);
  text-decoration: underline;
}

.social-auth {
  margin-top: 2rem;
}

.divider {
  position: relative;
  text-align: center;
  margin: 1.5rem 0;
}

.divider::before {
  content: "";
  position: absolute;
  top: 50%;
  left: 0;
  right: 0;
  height: 1px;
  background: var(--greyish);
}

.divider span {
  background: var(--card);
  color: var(--greyish);
  padding: 0 1rem;
  font-size: 0.9rem;
  position: relative;
  z-index: 1;
}

.social-buttons {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
}

.social-button {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  padding: 0.875rem;
  border: 2px solid var(--grey);
  border-radius: 12px;
  background: var(--card);
  color: var(--dark);
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s ease;
}

.social-button:hover {
  border-color: var(--green-glow);
  transform: translateY(-1px);
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.1);
}

.social-button.google:hover {
  border-color: #4285f4;
  color: #4285f4;
}

.social-button.apple:hover {
  border-color: var(--dark);
  color: var(--dark);
}

.social-icon {
  width: 20px;
  height: 20px;
}

.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  padding: 2rem;
}

.modal-content {
  background: var(--cards);
  border-radius: 20px;
  padding: 2rem;
  max-width: 400px;
  width: 100%;
  text-align: center;
  animation: modalSlideIn 0.3s ease-out;
}

@keyframes modalSlideIn {
  from {
    opacity: 0;
    transform: translateY(-50px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.success-icon {
  margin-bottom: 1rem;
}

.modal-content h3 {
  color: var(--green);
  margin-bottom: 0.5rem;
}

.modal-content p {
  color: var(--greyish);
  margin-bottom: 1.5rem;
  line-height: 1.5;
}

.modal-button {
  background: var(--greens);
  color: var(--card);
  border: none;
  padding: 0.875rem 2rem;
  border-radius: 12px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
}

.modal-button:hover {
  background: var(--green);
  transform: translateY(-2px);
}

/* Responsive Design */
@media (max-width: 768px) {
  .auth-container {
    padding: 1rem;
  }

  .auth-card {
    padding: 2rem;
    border-radius: 16px;
  }

  .auth-header h1 {
    font-size: 1.75rem;
  }

  .form-row {
    grid-template-columns: 1fr;
  }

  .social-buttons {
    grid-template-columns: 1fr;
  }

  .form-options {
    flex-direction: column;
    align-items: flex-start;
    gap: 1rem;
  }
}

@media (max-width: 480px) {
  .auth-card {
    padding: 1.5rem;
  }

  .auth-header h1 {
    font-size: 1.5rem;
  }
}
</style>
