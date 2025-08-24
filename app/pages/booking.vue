<template>
  <div class="booking-container">
    <div class="booking-content">
      <!-- Left Side - Booking Form -->
      <div class="booking-form-section">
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
        <div class="form-header">
          <h1 class="form-title">Book Your Experience</h1>
          <p class="form-subtitle">
            Schedule your personalized wellness treatment
          </p>
        </div>

        <form @submit.prevent="confirmBooking" class="booking-form">
          <!-- Service Selection -->
          <div class="form-group">
            <label class="form-label">Select Service</label>
            <div class="select-wrapper">
              <select
                v-model="bookingData.service"
                class="form-select"
                :class="{ error: errors.service }"
                @change="updateBookingSummary"
              >
                <option value="" disabled>Choose your treatment</option>
                <option
                  v-for="service in services"
                  :key="service.id"
                  :value="service"
                >
                  {{ service.name }} - R{{ service.price }}
                </option>
              </select>
              <svg
                class="select-arrow"
                width="20"
                height="20"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
              >
                <polyline points="6,9 12,15 18,9"></polyline>
              </svg>
            </div>
            <span v-if="errors.service" class="error-message">{{
              errors.service
            }}</span>
          </div>

          <!-- Date and Time Row -->
          <div class="form-row">
            <div class="form-group">
              <label class="form-label">Preferred Date</label>
              <input
                v-model="bookingData.date"
                type="date"
                class="form-input"
                :class="{ error: errors.date }"
                :min="minDate"
                @change="updateBookingSummary"
              />
              <span v-if="errors.date" class="error-message">{{
                errors.date
              }}</span>
            </div>
            <div class="form-group">
              <label class="form-label">Preferred Time</label>
              <div class="select-wrapper">
                <select
                  v-model="bookingData.time"
                  class="form-select"
                  :class="{ error: errors.time }"
                  @change="updateBookingSummary"
                >
                  <option value="">Select time</option>
                  <option
                    v-for="time in availableTimes"
                    :key="time"
                    :value="time"
                  >
                    {{ time }}
                  </option>
                </select>
                <svg
                  class="select-arrow"
                  width="20"
                  height="20"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                >
                  <polyline points="6,9 12,15 18,9"></polyline>
                </svg>
              </div>
              <span v-if="errors.time" class="error-message">{{
                errors.time
              }}</span>
            </div>
          </div>

          <!-- Therapist Selection -->
          <div class="form-group">
            <label class="form-label">Preferred Therapist</label>
            <div class="select-wrapper">
              <select
                v-model="bookingData.therapist"
                class="form-select"
                @change="updateBookingSummary"
              >
                <option value="" disabled>Any available therapist</option>
                <option
                  v-for="therapist in therapists"
                  :key="therapist.id"
                  :value="therapist"
                >
                  {{ therapist.name }} - {{ therapist.specialty }}
                </option>
              </select>
              <svg
                class="select-arrow"
                width="20"
                height="20"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
              >
                <polyline points="6,9 12,15 18,9"></polyline>
              </svg>
            </div>
          </div>

          <!-- Name Row -->
          <div class="form-row">
            <div class="form-group">
              <label class="form-label">First Name</label>
              <input
                v-model="bookingData.firstName"
                type="text"
                class="form-input"
                :class="{ error: errors.firstName }"
                placeholder="John"
              />
              <span v-if="errors.firstName" class="error-message">{{
                errors.firstName
              }}</span>
            </div>
            <div class="form-group">
              <label class="form-label">Last Name</label>
              <input
                v-model="bookingData.lastName"
                type="text"
                class="form-input"
                :class="{ error: errors.lastName }"
                placeholder="Doe"
              />
              <span v-if="errors.lastName" class="error-message">{{
                errors.lastName
              }}</span>
            </div>
          </div>

          <!-- Email -->
          <div class="form-group">
            <label class="form-label">Email</label>
            <input
              v-model="bookingData.email"
              type="email"
              class="form-input"
              :class="{ error: errors.email }"
              placeholder="john@example.com"
            />
            <span v-if="errors.email" class="error-message">{{
              errors.email
            }}</span>
          </div>

          <!-- Phone Number -->
          <div class="form-group">
            <label class="form-label">Phone Number</label>
            <input
              v-model="bookingData.phone"
              type="tel"
              class="form-input"
              :class="{ error: errors.phone }"
              placeholder="+1 (555) 123-4567"
            />
            <span v-if="errors.phone" class="error-message">{{
              errors.phone
            }}</span>
          </div>

          <!-- Special Requests -->
          <div class="form-group">
            <label class="form-label">Special Requests</label>
            <textarea
              v-model="bookingData.specialRequests"
              class="form-textarea"
              rows="4"
              placeholder="Any allergies, preferences, or special requests..."
            ></textarea>
          </div>

          <!-- Submit Button -->
          <button type="submit" class="confirm-btn" :disabled="isSubmitting">
            <span v-if="isSubmitting">Processing...</span>
            <span v-else>Confirm Booking</span>
          </button>
        </form>
      </div>

      <!-- Right Side - Booking Summary & What to Expect -->
      <div class="booking-sidebar">
        <!-- Booking Summary -->
        <div class="summary-card">
          <div class="summary-header">
            <Icon name="mdi:file-document" size="30" style="color: #3a7a68" />
            <h3>Booking Summary</h3>
          </div>

          <div v-if="!bookingData.service" class="summary-placeholder">
            Select a service to see booking details
          </div>

          <div v-else class="summary-content">
            <div class="summary-item">
              <span class="summary-label">Service:</span>
              <span class="summary-value">{{ bookingData.service.name }}</span>
            </div>
            <div class="summary-item">
              <span class="summary-label">Duration:</span>
              <span class="summary-value"
                >{{ bookingData.service.duration }} minutes</span
              >
            </div>
            <div class="summary-item">
              <span class="summary-label">Price:</span>
              <span class="summary-value"
                >R{{ bookingData.service.price }}</span
              >
            </div>
            <div v-if="bookingData.date" class="summary-item">
              <span class="summary-label">Date:</span>
              <span class="summary-value">{{
                formatDate(bookingData.date)
              }}</span>
            </div>
            <div v-if="bookingData.time" class="summary-item">
              <span class="summary-label">Time:</span>
              <span class="summary-value">{{ bookingData.time }}</span>
            </div>
            <div v-if="bookingData.therapist" class="summary-item">
              <span class="summary-label">Therapist:</span>
              <span class="summary-value">{{
                bookingData.therapist.name
              }}</span>
            </div>
            <div class="summary-total">
              <span class="total-label">Total:</span>
              <span class="total-value">R{{ bookingData.service.price }}</span>
            </div>
          </div>
        </div>

        <!-- What to Expect -->
        <div class="expect-card">
          <div class="expect-header">
            <Icon name="mdi:clock" size="30" style="color: #3a7a68" />
            <h3>What to Expect</h3>
          </div>

          <div class="expect-steps">
            <div class="expect-step">
              <div class="step-indicator arrival"></div>
              <div class="step-content">
                <h4>Arrival</h4>
                <p>Arrive 15 minutes early for consultation</p>
              </div>
            </div>

            <div class="expect-step">
              <div class="step-indicator consultation"></div>
              <div class="step-content">
                <h4>Consultation</h4>
                <p>Brief discussion of your needs and preferences</p>
              </div>
            </div>

            <div class="expect-step">
              <div class="step-indicator treatment"></div>
              <div class="step-content">
                <h4>Treatment</h4>
                <p>Personalized wellness experience</p>
              </div>
            </div>

            <div class="expect-step">
              <div class="step-indicator relaxation"></div>
              <div class="step-content">
                <h4>Relaxation</h4>
                <p>Take time to enjoy the after-treatment calm</p>
              </div>
            </div>
          </div>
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
        <div class="success-icon">✓</div>
        <h3>Booking Confirmed!</h3>
        <p>
          Your wellness experience has been scheduled. We'll send you a
          confirmation email shortly.
        </p>
        <div class="booking-details">
          <p><strong>Service:</strong> {{ confirmedBooking.service?.name }}</p>
          <p>
            <strong>Date:</strong> {{ formatDate(confirmedBooking.date ?? "") }}
          </p>
          <p><strong>Time:</strong> {{ confirmedBooking.time }}</p>
        </div>
        <button @click="closeSuccessModal" class="modal-btn">Close</button>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, reactive, computed, onMounted } from "vue";

export default {
  name: "BookingForm",
  setup() {
    // Reactive data
    const isSubmitting = ref(false);
    const showSuccessModal = ref(false);
    const confirmedBooking = ref({});
    const services = ref([]);
    const therapists = ref([]);

    const bookingData = reactive({
      service: "",
      date: "",
      time: "",
      therapist: "",
      firstName: "",
      lastName: "",
      email: "",
      phone: "",
      specialRequests: "",
    });

    const errors = reactive({
      service: "",
      date: "",
      time: "",
      firstName: "",
      lastName: "",
      email: "",
      phone: "",
    });

    // Static data
    const availableTimes = ref([
      "9:00 AM",
      "9:30 AM",
      "10:00 AM",
      "10:30 AM",
      "11:00 AM",
      "11:30 AM",
      "12:00 PM",
      "12:30 PM",
      "1:00 PM",
      "1:30 PM",
      "2:00 PM",
      "2:30 PM",
      "3:00 PM",
      "3:30 PM",
      "4:00 PM",
      "4:30 PM",
      "5:00 PM",
      "5:30 PM",
    ]);

    // Fetch data from JSON file
    onMounted(async () => {
      try {
        const response = await fetch("/glowtime.json");
        const data = await response.json();
        services.value = data.services;
        therapists.value = data.therapists;
      } catch (error) {
        console.error("Error fetching data:", error);
      }
    });

    // Computed properties
    const minDate = computed(() => {
      const tomorrow = new Date();
      tomorrow.setDate(tomorrow.getDate() + 1);
      return tomorrow.toISOString().split("T")[0];
    });

    const goBack = () => {
      console.log("Navigating back to website");
      window.history.back();
    };

    const validateForm = () => {
      // Reset errors
      Object.keys(errors).forEach((key) => (errors[key] = ""));

      let isValid = true;

      if (!bookingData.service) {
        errors.service = "Please select a service";
        isValid = false;
      }

      if (!bookingData.date) {
        errors.date = "Please select a date";
        isValid = false;
      }

      if (!bookingData.time) {
        errors.time = "Please select a time";
        isValid = false;
      }

      if (!bookingData.firstName.trim()) {
        errors.firstName = "First name is required";
        isValid = false;
      }

      if (!bookingData.lastName.trim()) {
        errors.lastName = "Last name is required";
        isValid = false;
      }

      if (!bookingData.email.trim()) {
        errors.email = "Email is required";
        isValid = false;
      } else if (!/\S+@\S+\.\S+/.test(bookingData.email)) {
        errors.email = "Please enter a valid email";
        isValid = false;
      }

      if (!bookingData.phone.trim()) {
        errors.phone = "Phone number is required";
        isValid = false;
      }

      return isValid;
    };

    const confirmBooking = async () => {
      if (!validateForm()) {
        return;
      }

      isSubmitting.value = true;

      try {
        // Simulate API call
        await new Promise((resolve) => setTimeout(resolve, 2000));

        // Store confirmed booking data
        confirmedBooking.value = { ...bookingData };

        // Show success modal
        showSuccessModal.value = true;

        // Reset form
        Object.keys(bookingData).forEach((key) => {
          bookingData[key] = "";
        });
      } catch (error) {
        alert("There was an error processing your booking. Please try again.");
      } finally {
        isSubmitting.value = false;
      }
    };

    const closeSuccessModal = () => {
      showSuccessModal.value = false;
      confirmedBooking.value = {};
    };

    const updateBookingSummary = () => {
      // Trigger reactivity for summary update
    };

    const formatDate = (dateString) => {
      if (!dateString) return "";
      const date = new Date(dateString);
      return date.toLocaleDateString("en-US", {
        weekday: "long",
        year: "numeric",
        month: "long",
        day: "numeric",
      });
    };

    return {
      bookingData,
      errors,
      services,
      therapists,
      availableTimes,
      minDate,
      isSubmitting,
      showSuccessModal,
      confirmedBooking,
      goBack,
      confirmBooking,
      closeSuccessModal,
      updateBookingSummary,
      formatDate,
    };
  },
};
</script>

<style scoped>
.booking-container {
  min-height: 100vh;
  background: var(--background);
  font-family: system-ui, -apple-system, sans-serif;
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

.booking-content {
  display: grid;
  grid-template-columns: 1fr 400px;
  gap: 2rem;
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem;
}

.booking-form-section {
  background: var(--cards);
  border-radius: 1rem;
  padding: 2rem;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
}

.form-header {
  margin-bottom: 2rem;
}

.form-title {
  font-size: 2rem;
  font-weight: 700;
  color: var(--green);
  margin: 0 0 0.5rem 0;
}

.form-subtitle {
  color: var(--greyish);
  font-size: 1.1rem;
  margin: 0;
}

.booking-form {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.form-label {
  font-weight: 600;
  color: var(--dark);
  font-size: 0.875rem;
}

.form-input,
.form-textarea {
  padding: 0.875rem;
  border: 2px solid var(--grey);
  border-radius: 0.75rem;
  font-size: 1rem;
  transition: all 0.2s;
  background: var(--card);
}

.form-input:focus,
.form-textarea:focus {
  outline: none;
  border-color: var(--green);
  box-shadow: 0 0 0 3px rgba(5, 150, 105, 0.1);
}

.form-input.error,
.form-select.error {
  border-color: var(--red);
}

.select-wrapper {
  position: relative;
}

.form-select {
  padding: 0.875rem;
  padding-right: 2.5rem;
  border: 2px solid var(--grey);
  border-radius: 0.75rem;
  font-size: 1rem;
  background: var(--card);
  cursor: pointer;
  transition: all 0.2s;
  width: 100%;
  appearance: none;
}

.form-select:focus {
  outline: none;
  border-color: var(--green);
  box-shadow: 0 0 0 3px rgba(5, 150, 105, 0.1);
}

.select-arrow {
  position: absolute;
  right: 0.75rem;
  top: 50%;
  transform: translateY(-50%);
  pointer-events: none;
  color: var(--greyish);
}

.form-textarea {
  resize: vertical;
  min-height: 100px;
}

.error-message {
  color: var(--red);
  font-size: 0.875rem;
  margin-top: 0.25rem;
}

.confirm-btn {
  background: var(--greens);
  color: var(--card);
  border: none;
  padding: 1rem 2rem;
  border-radius: 0.75rem;
  font-weight: 600;
  font-size: 1.1rem;
  cursor: pointer;
  transition: all 0.2s;
  margin-top: 1rem;
  box-shadow: 0 4px 12px rgba(5, 150, 105, 0.3);
}

.confirm-btn:hover:not(:disabled) {
  background: var(--green);
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(5, 150, 105, 0.4);
}

.confirm-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
  transform: none;
}

/* Sidebar Styles */
.booking-sidebar {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.summary-card,
.expect-card {
  background: var(--cards);
  border-radius: 1rem;
  padding: 1.5rem;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
}

.summary-header,
.expect-header {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  margin-bottom: 1.5rem;
  padding-bottom: 0.75rem;
  border-bottom: 1px solid var(--grey);
}

.summary-header h3,
.expect-header h3 {
  font-size: 1.25rem;
  font-weight: 600;
  color: var(--green);
  margin: 0;
}

.summary-header .icon,
.expect-header .icon {
  color: var(--green);
}

.summary-placeholder {
  color: var(--greyish);
  text-align: center;
  padding: 2rem 0;
  font-style: italic;
}

.summary-content {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.summary-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.summary-label {
  color: var(--greyish);
  font-weight: 500;
}

.summary-value {
  color: var(--dark);
  font-weight: 600;
}

.summary-total {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 1rem;
  border-top: 1px solid var(--grey);
  margin-top: 0.5rem;
}

.total-label {
  font-size: 1.125rem;
  font-weight: 600;
  color: var(--dark);
}

.total-value {
  font-size: 1.25rem;
  font-weight: 700;
  color: var(--green);
}

/* What to Expect Styles */
.expect-steps {
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
}

.expect-step {
  display: flex;
  align-items: flex-start;
  gap: 1rem;
}

.step-indicator {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  flex-shrink: 0;
  margin-top: 0.25rem;
}

.step-indicator.arrival {
  background-color: var(--green);
}

.step-indicator.consultation {
  background-color: var(--green);
}

.step-indicator.treatment {
  background-color: var(--gold);
}

.step-indicator.relaxation {
  background-color: var(--gold);
}

.step-content h4 {
  font-size: 1rem;
  font-weight: 600;
  color: var(--dark);
  margin: 0 0 0.25rem 0;
}

.step-content p {
  color: var(--greyish);
  font-size: 0.875rem;
  margin: 0;
}

/* Modal Styles */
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
}

.modal-content {
  background: var(--cards);
  padding: 2rem;
  border-radius: 1rem;
  width: 90%;
  max-width: 500px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  text-align: center;
}

.success-modal {
  max-width: 400px;
}

.success-icon {
  width: 60px;
  height: 60px;
  background: var(--green);
  color: var(--card);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.5rem;
  font-weight: bold;
  margin: 0 auto 1rem;
}

.success-modal h3 {
  color: var(--dark);
  margin: 0 0 1rem 0;
}

.success-modal p {
  color: var(--greyish);
  margin: 0 0 1.5rem 0;
}

.booking-details {
  background: var(--cards);
  border-radius: 0.5rem;
  padding: 1rem;
  margin: 1rem 0;
  text-align: left;
}

.booking-details p {
  margin: 0.5rem 0;
  color: var(--greyish);
}

.modal-btn {
  background: var(--green);
  color: var(--card);
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 0.5rem;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.2s;
}

.modal-btn:hover {
  background: var(--green-glow);
}

@media (max-width: 768px) {
  .booking-content {
    grid-template-columns: 1fr;
    gap: 1.5rem;
    padding: 1.5rem;
  }

  .booking-form-section {
    padding: 1.5rem;
  }

  .form-title {
    font-size: 1.8rem;
  }

  .form-subtitle {
    font-size: 1rem;
  }

  .form-row {
    grid-template-columns: 1fr;
  }

  .booking-sidebar {
    gap: 1rem;
  }

  .summary-card,
  .expect-card {
    padding: 1rem;
  }

  .summary-header h3,
  .expect-header h3 {
    font-size: 1.1rem;
  }

  .modal-content {
    padding: 1.5rem;
    width: 95%;
  }

  .success-modal {
    max-width: 350px;
  }
}

@media (max-width: 480px) {
  .booking-content {
    padding: 1rem;
  }

  .back-link {
    margin-bottom: 1rem;
  }

  .booking-form-section {
    padding: 1rem;
  }

  .form-title {
    font-size: 1.5rem;
  }

  .form-subtitle {
    font-size: 0.9rem;
  }

  .booking-form {
    gap: 1rem;
  }

  .form-input,
  .form-textarea,
  .form-select {
    padding: 0.75rem;
    font-size: 0.9rem;
  }

  .form-label {
    font-size: 0.8rem;
  }

  .confirm-btn {
    padding: 0.75rem 1.5rem;
    font-size: 1rem;
  }

  .summary-card,
  .expect-card {
    padding: 0.75rem;
  }

  .summary-header h3,
  .expect-header h3 {
    font-size: 1rem;
  }

  .summary-label,
  .summary-value {
    font-size: 0.9rem;
  }

  .total-label {
    font-size: 1rem;
  }

  .total-value {
    font-size: 1.1rem;
  }

  .step-content h4 {
    font-size: 0.9rem;
  }

  .step-content p {
    font-size: 0.8rem;
  }

  .modal-content {
    padding: 1rem;
    width: 98%;
  }

  .success-icon {
    width: 50px;
    height: 50px;
    font-size: 1.25rem;
  }

  .success-modal h3 {
    font-size: 1.1rem;
  }

  .success-modal p {
    font-size: 0.9rem;
  }

  .modal-btn {
    padding: 0.5rem 1rem;
    font-size: 0.9rem;
  }
}
</style>
