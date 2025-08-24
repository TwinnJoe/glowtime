<template>
  <div class="wellness-dashboard">
    <!-- Header -->
    <header class="dashboard-header">
      <div class="header-content">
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
        <h1 class="welcome-title">Welcome back, {{ userName }}!</h1>
        <p class="welcome-subtitle">Your wellness journey continues</p>
      </div>
      <NuxtLink to="/booking"
        ><button class="book-appointment-btn">
          Book New Appointment
        </button></NuxtLink
      >
    </header>

    <!-- Stats Cards -->
    <div class="stats-grid">
      <!-- Membership Status -->
      <div class="stat-card">
        <div class="stat-header">
          <span class="stat-label">Membership Status</span>
          <div class="crown-icon"><Icon name="mdi:crown" size="30" /></div>
        </div>
        <h3 class="stat-value gold">{{ membershipStatus }}</h3>
        <p class="stat-detail">{{ membershipPoints }} points earned</p>
      </div>

      <!-- Next Reward -->
      <div class="stat-card">
        <div class="stat-header">
          <span class="stat-label">Next Reward</span>
          <div class="star-icon"><Icon name="mdi:star" size="30" /></div>
        </div>
        <h3 class="stat-value">{{ nextReward }}</h3>
        <p class="stat-detail">{{ pointsToNextReward }} points to go</p>
      </div>

      <!-- Wellness Score -->
      <div class="stat-card">
        <div class="stat-header">
          <span class="stat-label">Wellness Score</span>
          <div class="heart-icon"><Icon name="mdi:heart" size="30" /></div>
        </div>
        <h3 class="stat-value wellness-score">{{ wellnessScore }}%</h3>
        <p class="stat-detail">{{ getScoreDescription(wellnessScore) }}</p>
      </div>
    </div>
    <div class="content">
      <!-- Upcoming Appointments -->
      <section class="appointments-section">
        <div class="section-header">
          <h2>Upcoming Appointments</h2>
          <p class="section-subtitle">Your scheduled wellness sessions</p>
        </div>

        <div class="appointments-list">
          <div
            v-for="appointment in upcomingAppointments"
            :key="appointment.id"
            class="appointment-card"
            :class="{ cancelled: appointment.status === 'cancelled' }"
          >
            <div class="appointment-icon">
              <Icon name="mdi:calendar" size="30" />
            </div>
            <div class="appointment-details">
              <h4 class="appointment-title">{{ appointment.service }}</h4>
              <p class="appointment-provider">
                with {{ appointment.provider }}
              </p>
              <div
                class="appointment-status"
                v-if="appointment.status === 'cancelled'"
              >
                <span class="status-badge cancelled">Cancelled</span>
              </div>
            </div>
            <div class="appointment-datetime">
              <p class="appointment-date">{{ appointment.date }}</p>
              <p class="appointment-time">
                <Icon name="mdi:clock" size="20" /> {{ appointment.time }}
              </p>
            </div>
            <div
              class="appointment-actions"
              v-if="appointment.status !== 'cancelled'"
            >
              <button
                class="action-btn secondary"
                @click="openRescheduleModal(appointment)"
              >
                Reschedule
              </button>
              <button
                class="action-btn danger"
                @click="cancelAppointment(appointment.id)"
              >
                Cancel
              </button>
            </div>
            <div class="cancelled-message" v-else>
              <p class="cancelled-text">This appointment has been cancelled</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Recent Visits -->
      <section class="visits-section">
        <div class="section-header">
          <h2>Recent Visits</h2>
          <p class="section-subtitle">Your wellness journey history</p>
        </div>

        <div class="visits-list">
          <div v-for="visit in recentVisits" :key="visit.id" class="visit-card">
            <div class="visit-avatar">
              <Icon name="mdi:user" size="30" />
            </div>
            <div class="visit-details">
              <h4 class="visit-title">{{ visit.service }}</h4>
              <p class="visit-date">{{ visit.date }}</p>
            </div>
            <button class="book-again-btn" @click="bookAgain(visit)">
              Book Again
            </button>
          </div>
        </div>
      </section>
    </div>

    <!-- New Appointment Booking Modal -->
    <div
      v-if="showBookingModal"
      class="modal-overlay"
      @click="closeBookingModal"
    >
      <div class="modal-content booking-modal" @click.stop>
        <div class="modal-header">
          <h3>Book New Appointment</h3>
          <button class="close-btn" @click="closeBookingModal">✕</button>
        </div>

        <div class="booking-form">
          <div class="form-section">
            <label class="form-label">Select Service *</label>
            <select v-model="newBooking.service" class="form-input" required>
              <option value="">Choose a service</option>
              <option
                v-for="service in availableServices"
                :key="service.name"
                :value="service.name"
              >
                {{ service.name }} - R{{ service.price }} ({{
                  service.duration
                }})
              </option>
            </select>
          </div>

          <div class="form-row">
            <div class="form-section">
              <label class="form-label">Preferred Date *</label>
              <input
                v-model="newBooking.date"
                type="date"
                class="form-input"
                :min="getTodayDate()"
                required
              />
            </div>
            <div class="form-section">
              <label class="form-label">Preferred Time *</label>
              <select v-model="newBooking.time" class="form-input" required>
                <option value="">Select time</option>
                <option
                  v-for="time in availableTimeSlots"
                  :key="time.value"
                  :value="time.value"
                >
                  {{ time.label }}
                </option>
              </select>
            </div>
          </div>

          <div class="form-section">
            <label class="form-label">Preferred Therapist</label>
            <select v-model="newBooking.provider" class="form-input">
              <option value="">Any available therapist</option>
              <option
                v-for="therapist in availableTherapists"
                :key="therapist.name"
                :value="therapist.name"
              >
                {{ therapist.name }} - {{ therapist.specialty }}
              </option>
            </select>
          </div>

          <div class="form-section">
            <label class="form-label">Special Requests</label>
            <textarea
              v-model="newBooking.notes"
              class="form-textarea"
              placeholder="Any specific preferences, allergies, or special requests..."
              rows="3"
            ></textarea>
          </div>
        </div>

        <div class="modal-actions">
          <button @click="closeBookingModal" class="action-btn secondary">
            Cancel
          </button>
          <button
            @click="confirmBooking"
            class="action-btn primary"
            :disabled="!isBookingValid"
          >
            Book Appointment
          </button>
        </div>
      </div>
    </div>

    <!-- Reschedule Modal -->
    <div
      v-if="showRescheduleModal"
      class="modal-overlay"
      @click="closeRescheduleModal"
    >
      <div class="modal-content reschedule-modal" @click.stop>
        <div class="modal-header">
          <h3>Reschedule Appointment</h3>
          <button class="close-btn" @click="closeRescheduleModal">✕</button>
        </div>

        <div class="current-appointment-info">
          <h4>Current Appointment:</h4>
          <p>
            <strong>{{ rescheduleAppointment.service }}</strong>
          </p>
          <p>
            {{ rescheduleAppointment.date }} at {{ rescheduleAppointment.time }}
          </p>
          <p>with {{ rescheduleAppointment.provider }}</p>
        </div>

        <div class="booking-form">
          <div class="form-row">
            <div class="form-section">
              <label class="form-label">New Date *</label>
              <input
                v-model="rescheduleData.date"
                type="date"
                class="form-input"
                :min="getTodayDate()"
                required
              />
            </div>
            <div class="form-section">
              <label class="form-label">New Time *</label>
              <select v-model="rescheduleData.time" class="form-input" required>
                <option value="">Select time</option>
                <option
                  v-for="time in availableTimeSlots"
                  :key="time.value"
                  :value="time.value"
                >
                  {{ time.label }}
                </option>
              </select>
            </div>
          </div>

          <div class="form-section">
            <label class="form-label">Reason for Rescheduling</label>
            <textarea
              v-model="rescheduleData.reason"
              class="form-textarea"
              placeholder="Optional: Let us know why you need to reschedule..."
              rows="2"
            ></textarea>
          </div>
        </div>

        <div class="modal-actions">
          <button @click="closeRescheduleModal" class="action-btn secondary">
            Cancel
          </button>
          <button
            @click="confirmReschedule"
            class="action-btn primary"
            :disabled="!isRescheduleValid"
          >
            Confirm Reschedule
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, reactive, computed, onMounted } from "vue";

export default {
  name: "WellnessDashboard",
  setup() {
    // Reactive data from JSON
    const userName = ref("Emma");
    const membershipStatus = ref("Gold Member");
    const membershipPoints = ref(0);
    const pointsToNextReward = ref(0);
    const nextReward = ref("");
    const wellnessScore = ref(0);
    const upcomingAppointments = ref([]);
    const recentVisits = ref([]);
    const availableServices = ref([]);
    const availableTherapists = ref([]);
    const availableTimeSlots = ref([]);

    // Modal states
    const showBookingModal = ref(false);
    const showRescheduleModal = ref(false);
    const rescheduleAppointment = ref({});

    const newBooking = reactive({
      service: "",
      date: "",
      time: "",
      provider: "",
      notes: "",
    });

    const rescheduleData = reactive({
      date: "",
      time: "",
      reason: "",
    });

    onMounted(async () => {
      try {
        const response = await fetch("/glowtime.json");
        if (!response.ok) {
          throw new Error(`HTTP error! status: ${response.status}`);
        }
        const data = await response.json();

        // Load user profile data
        if (data.user) {
          userName.value = data.user.name || "Emma";
          membershipStatus.value = data.user.membershipStatus || "Gold Member";
          membershipPoints.value = data.user.membershipPoints || 1250;
          pointsToNextReward.value = data.user.pointsToNextReward || 250;
          nextReward.value = data.user.nextReward || "Free 60-min Massage";
          wellnessScore.value = data.user.wellnessScore || 85;
        }

        // Load services data
        if (data.services && Array.isArray(data.services)) {
          availableServices.value = data.services;
        }

        // Load therapists data
        if (data.therapists && Array.isArray(data.therapists)) {
          availableTherapists.value = data.therapists;
        }

        // Load time slots data
        if (data.timeSlots && Array.isArray(data.timeSlots)) {
          availableTimeSlots.value = data.timeSlots;
        }

        // Process appointments
        if (data.appointments && Array.isArray(data.appointments)) {
          const today = new Date().toISOString().split("T")[0];

          // Split appointments into upcoming & past
          upcomingAppointments.value = data.appointments.filter((app) => {
            const appDate = new Date(app.date).toISOString().split("T")[0];
            return appDate >= today;
          });

          recentVisits.value = data.appointments.filter((app) => {
            const appDate = new Date(app.date).toISOString().split("T")[0];
            return appDate < today;
          });

          // Sort
          upcomingAppointments.value.sort(
            (a, b) => new Date(a.date) - new Date(b.date)
          );
          recentVisits.value.sort(
            (a, b) => new Date(b.date) - new Date(a.date)
          );
          recentVisits.value = recentVisits.value.slice(0, 5);
        }
      } catch (error) {
        console.error("Error fetching data:", error);
        // Set default values if JSON loading fails
        membershipPoints.value = 1250;
        pointsToNextReward.value = 250;
        nextReward.value = "Free 60-min Massage";
        wellnessScore.value = 85;
      }
    });

    // Computed properties
    const isBookingValid = computed(() => {
      return !!newBooking.service && !!newBooking.date && !!newBooking.time;
    });

    const isRescheduleValid = computed(() => {
      return !!rescheduleData.date && !!rescheduleData.time;
    });

    // Helper functions
    const getScoreDescription = (score) => {
      if (score >= 90) return "Excellent progress!";
      if (score >= 75) return "Great progress!";
      if (score >= 60) return "Good progress!";
      if (score >= 45) return "Making progress!";
      return "Keep going!";
    };

    const goBack = () => {
      console.log("Navigating back to website");
      window.history.back();
    };

    const getTodayDate = () => {
      const today = new Date();
      return today.toISOString().split("T")[0];
    };

    const formatTime = (timeString) => {
      if (!timeString) throw new Error("Time string is required");
      const time = new Date(`2024-01-01T${timeString}:00`);
      if (isNaN(time.getTime())) throw new Error("Invalid time format");
      return time.toLocaleTimeString("en-US", {
        hour: "numeric",
        minute: "2-digit",
        hour12: true,
      });
    };

    const formatDate = (dateString) => {
      if (!dateString) throw new Error("Date string is required");
      const date = new Date(dateString);
      if (isNaN(date.getTime())) throw new Error("Invalid date format");
      return date.toLocaleDateString("en-US", {
        year: "numeric",
        month: "long",
        day: "numeric",
      });
    };

    const closeBookingModal = () => {
      showBookingModal.value = false;
      Object.assign(newBooking, {
        service: "",
        date: "",
        time: "",
        provider: "",
        notes: "",
      });
    };

    const confirmBooking = () => {
      if (!isBookingValid.value) {
        alert("Please fill in all required fields");
        return;
      }

      const serviceName =
        newBooking.service.split(" - ")[0] || newBooking.service;
      const newAppointment = {
        id: Date.now(),
        service: serviceName,
        provider: newBooking.provider || "Staff Member",
        date: formatDate(newBooking.date),
        time: formatTime(newBooking.time),
        status: "scheduled",
      };

      upcomingAppointments.value.push(newAppointment);
      closeBookingModal();

      alert(
        `Appointment successfully booked!\n\nService: ${serviceName}\nDate: ${newAppointment.date}\nTime: ${newAppointment.time}\nTherapist: ${newAppointment.provider}`
      );
    };

    // Reschedule functions
    const openRescheduleModal = (appointment) => {
      rescheduleAppointment.value = { ...appointment };
      showRescheduleModal.value = true;
    };

    const closeRescheduleModal = () => {
      showRescheduleModal.value = false;
      rescheduleAppointment.value = {};
      Object.assign(rescheduleData, {
        date: "",
        time: "",
        reason: "",
      });
    };

    const confirmReschedule = () => {
      if (!isRescheduleValid.value) {
        alert("Please select a new date and time");
        return;
      }

      const appointmentIndex = upcomingAppointments.value.findIndex(
        (app) => app.id === rescheduleAppointment.value.id
      );

      if (appointmentIndex !== -1) {
        const newDate = rescheduleData.date;
        const newTime = rescheduleData.time;

        if (newDate && newTime) {
          upcomingAppointments.value[appointmentIndex].date =
            formatDate(newDate);
          upcomingAppointments.value[appointmentIndex].time =
            formatTime(newTime);
          closeRescheduleModal();
          alert("Appointment successfully rescheduled!");
        }
      }
    };

    const cancelAppointment = (appointmentId) => {
      if (
        confirm(
          "Are you sure you want to cancel this appointment?\n\nNote: Cancellations made less than 24 hours in advance may be subject to a cancellation fee."
        )
      ) {
        const appointment = upcomingAppointments.value.find(
          (app) => app.id === appointmentId
        );
        if (appointment) {
          appointment.status = "cancelled";
          alert(
            "Appointment has been cancelled. You will receive a confirmation email shortly."
          );
        }
      }
    };

    const bookAgain = (visit) => {
      // Find the matching service from availableServices
      const matchingService = availableServices.value.find(
        (service) =>
          service.name === visit.service ||
          service.name.includes(visit.service) ||
          visit.service.includes(service.name)
      );

      // Set the service name exactly as it appears in the dropdown
      if (matchingService) {
        newBooking.service = matchingService.name;
      } else {
        // Fallback to the original service name
        newBooking.service = visit.service;
      }

      // Set the provider if available
      if (visit.provider) {
        newBooking.provider = visit.provider;
      }

      showBookingModal.value = true;
    };

    return {
      // Data from JSON
      userName,
      membershipStatus,
      membershipPoints,
      pointsToNextReward,
      nextReward,
      wellnessScore,
      upcomingAppointments,
      recentVisits,
      availableServices,
      availableTherapists,
      availableTimeSlots,

      // Modal states
      showBookingModal,
      showRescheduleModal,
      rescheduleAppointment,
      newBooking,
      rescheduleData,

      // Computed
      isBookingValid,
      isRescheduleValid,

      // Methods
      getScoreDescription,
      goBack,
      getTodayDate,
      closeBookingModal,
      confirmBooking,
      openRescheduleModal,
      closeRescheduleModal,
      confirmReschedule,
      cancelAppointment,
      bookAgain,
    };
  },
};
</script>

<style scoped>
.wellness-dashboard {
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

.dashboard-header {
  background: var(--background);
  padding: 1.5rem 2rem;
  display: flex;
  max-width: 1200px;
  margin: 0 auto;
  justify-content: space-between;
  align-items: flex-start;
  flex-wrap: wrap;
  gap: 1rem;
}

.header-content {
  display: flex;
  flex-direction: column;
  flex-grow: 1;
}

.book-appointment-btn {
  background: var(--greens);
  color: var(--card);
  border: none;
  padding: 0.875rem 1.75rem;
  border-radius: 0.75rem;
  font-weight: 600;
  font-size: 1rem;
  cursor: pointer;
  transition: all 0.2s;
  box-shadow: 0 4px 12px rgba(5, 150, 105, 0.3);
  align-self: center;
  margin-top: 0.5rem;
}

.book-appointment-btn:hover {
  background: var(--green-glow);
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(5, 150, 105, 0.4);
}

/* Keep your existing title styles */
.welcome-title {
  font-size: 2.5rem;
  font-weight: 700;
  color: var(--green);
  margin: 0;
}

.welcome-subtitle {
  color: var(--greyish);
  font-size: 1.1rem;
  margin: 0.5rem 0 0 0;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 1.5rem;
  padding: 2rem;
  max-width: 1200px;
  margin: 0 auto;
}

.stat-card {
  background: var(--cards);
  padding: 1.5rem;
  border-radius: 1rem;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
  transition: transform 0.2s, box-shadow 0.2s;
}

.stat-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.12);
}

.stat-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.stat-label {
  color: var(--greyish);
  font-weight: 500;
  font-size: 0.875rem;
}

.crown-icon,
.star-icon,
.heart-icon {
  font-size: 1.5rem;
  color: var(--green);
}

.stat-value {
  font-size: 1.5rem;
  font-weight: 700;
  margin: 0.5rem 0;
  color: var(--dark);
}

.stat-value.gold {
  color: var(--dark);
}

.stat-value.wellness-score {
  color: var(--dark);
}

.stat-detail {
  color: var(--greyish);
  font-size: 0.875rem;
  margin: 0;
}

.content {
  display: flex;
}

.appointments-section,
.visits-section {
  max-width: 800px;
  margin: 0 auto;
  padding: 2rem;
}

.section-header {
  margin-bottom: 1.5rem;
}

.section-header h2 {
  font-size: 1.875rem;
  font-weight: 700;
  color: var(--green);
  margin: 0 0 0.5rem 0;
}

.section-subtitle {
  color: var(--greyish);
  margin: 0;
}

.appointments-list,
.visits-list {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.appointment-card,
.visit-card {
  background: var(--cards);
  padding: 1.5rem;
  border-radius: 1rem;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
  display: flex;
  align-items: center;
  gap: 1rem;
  transition: transform 0.2s, box-shadow 0.2s;
}

.appointment-card:hover,
.visit-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
}

.appointment-card.cancelled {
  opacity: 0.7;
  background: var(--grey);
  border: 2px dashed var(--greyish);
}

.appointment-icon,
.visit-avatar {
  background: var(--green);
  color: var(--card);
  width: 50px;
  height: 50px;
  border-radius: 0.75rem;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.25rem;
}

.appointment-details,
.visit-details {
  flex: 1;
}

.appointment-title,
.visit-title {
  font-size: 1.125rem;
  font-weight: 600;
  color: var(--dark);
  margin: 0 0 0.25rem 0;
}

.appointment-provider,
.visit-date {
  color: var(--greyish);
  font-size: 0.875rem;
  margin: 0;
}

.appointment-status {
  margin-top: 0.5rem;
}

.status-badge {
  padding: 0.25rem 0.75rem;
  border-radius: 1rem;
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
}

.status-badge.cancelled {
  background: var(--goldshade-glow);
  color: var(--red);
}

.appointment-datetime {
  text-align: right;
  margin-right: 1rem;
}

.appointment-date {
  font-weight: 600;
  color: var(--greyish);
  margin: 0 0 0.25rem 0;
}

.appointment-time {
  color: var(--green);
  font-size: 0.875rem;
  margin: 0;
}

.appointment-actions {
  display: flex;
  gap: 0.75rem;
}

.cancelled-message {
  text-align: center;
  margin-right: 1rem;
}

.cancelled-text {
  color: var(--greyish);
  font-style: italic;
  font-size: 0.875rem;
  margin: 0;
}

.action-btn {
  padding: 0.5rem 1rem;
  border-radius: 0.5rem;
  font-weight: 500;
  font-size: 0.875rem;
  cursor: pointer;
  transition: all 0.2s;
  border: none;
}

.action-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.action-btn.primary {
  background: var(--goldshade-glow);
  color: var(--red);
}

.action-btn.primary:hover:not(:disabled) {
  background: var(--goldshade);
}

.action-btn.secondary {
  background: var(--grey);
  color: var(--green);
}

.action-btn.secondary:hover {
  background: var(--goldshade);
}

.action-btn.danger {
  background: var(--goldshade);
  color: var(--red);
}

.action-btn.danger:hover {
  background: var(--grey);
}

.action-btn:hover:not(:disabled) {
  transform: translateY(-1px);
}

.visit-rating {
  margin-right: 1rem;
}

.stars {
  display: flex;
  gap: 0.125rem;
}

.star {
  font-size: 0.875rem;
  opacity: 0.3;
}

.star.filled {
  opacity: 1;
}

.book-again-btn {
  background: var(--greens);
  color: var(--card);
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 0.5rem;
  font-weight: 500;
  font-size: 0.875rem;
  cursor: pointer;
  transition: all 0.2s;
}

.book-again-btn:hover {
  background: var(--green);
  transform: translateY(-1px);
}

/* Modal Styles */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.6);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  padding: 1rem;
  animation: fadeIn 0.3s ease;
}

.modal-content {
  background: var(--background);
  border-radius: 1rem;
  width: 100%;
  max-width: 600px;
  max-height: 90vh;
  overflow-y: auto;
  box-shadow: 0 25px 50px rgba(0, 0, 0, 0.25);
  animation: slideUp 0.3s ease;
  z-index: 1001;
}

.booking-modal {
  border-top: 4px solid var(--green);
}

.reschedule-modal {
  border-top: 4px solid var(--gold);
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.5rem 2rem;
  border-bottom: 1px solid var(--grey);
  background: var(--color-cards);
  border-radius: 1rem 1rem 0 0;
}

.modal-header h3 {
  margin: 0;
  color: var(--dark);
  font-size: 1.5rem;
  font-weight: 700;
}

.close-btn {
  background: none;
  border: none;
  font-size: 1.5rem;
  color: var(--greyish);
  cursor: pointer;
  padding: 0.25rem;
  border-radius: 0.25rem;
  transition: all 0.2s;
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.close-btn:hover {
  background: var(--card);
  color: var(--red);
}

.booking-form {
  padding: 1.5rem 2rem;
}

.form-section {
  margin-bottom: 1.5rem;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.5rem;
}

.form-label {
  display: block;
  font-weight: 600;
  color: var(--dark);
  margin-bottom: 0.5rem;
  font-size: 0.875rem;
}

.form-label:after {
  content: "*";
  color: var(--red);
  margin-left: 0.25rem;
  display: none;
}

.form-label[required]:after {
  display: inline;
}

.form-input,
.form-textarea {
  width: 100%;
  padding: 0.875rem;
  color: var(--dark);
  border: 2px solid var(--greyish);
  border-radius: 0.5rem;
  font-size: 1rem;
  transition: all 0.2s;
  background: var(--background);
  box-sizing: border-box;
}

.form-input:focus,
.form-textarea:focus {
  outline: none;
  border-color: var(--green);
  box-shadow: 0 0 0 3px rgba(5, 150, 105, 0.1);
  background: var(--background);
}

.form-textarea {
  min-height: 100px;
  resize: vertical;
}

.current-appointment-info {
  padding: 1rem 2rem;
  background: var(--background);
  border-bottom: 1px solid var(--grey);
  margin-bottom: 1.5rem;
}

.current-appointment-info h4 {
  margin: 0 0 0.5rem 0;
  color: var(--dark);
  font-size: 1rem;
}

.current-appointment-info p {
  margin: 0.25rem 0;
  color: var(--greyish);
  font-size: 0.875rem;
}

.modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 1rem;
  padding: 1.5rem 2rem;
  border-top: 1px solid var(--grey);
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

@keyframes slideUp {
  from {
    transform: translateY(20px);
    opacity: 0.8;
  }
  to {
    transform: translateY(1);
    opacity: 1;
  }
}

@media (max-width: 768px) {
  .content {
    display: block;
  }

  .dashboard-header {
    padding: 1rem;
    flex-direction: column;
    align-items: stretch;
  }

  .welcome-title {
    font-size: 2rem;
  }

  .welcome-subtitle {
    font-size: 1rem;
  }

  .stats-grid {
    grid-template-columns: 1fr;
    gap: 1rem;
    padding: 1.5rem;
  }

  .stat-card {
    padding: 1rem;
  }

  .appointments-section,
  .visits-section {
    display: block;
    padding: 1.5rem;
    max-width: 100%;
  }

  .appointments-list,
  .visits-list {
    display: block;
  }

  .appointment-card,
  .visit-card {
    flex-direction: column;
    align-items: flex-start;
    padding: 1rem;
  }

  .appointment-datetime {
    text-align: left;
    margin-right: 0;
  }

  .appointment-actions {
    justify-content: flex-start;
    width: 100%;
  }

  .form-row {
    grid-template-columns: 1fr;
  }

  .modal-content {
    max-width: 500px;
    padding: 1rem;
  }

  .modal-header {
    padding: 1rem;
  }

  .modal-header h3 {
    font-size: 1.25rem;
  }

  .booking-form {
    padding: 1rem;
  }

  .modal-actions {
    flex-direction: column;
    gap: 0.5rem;
  }
}

@media (max-width: 480px) {
  .content {
    display: block;
  }

  .dashboard-header {
    padding: 0.75rem;
    align-items: center;
  }

  .back-link {
    margin-bottom: 1rem;
  }

  .welcome-title {
    font-size: 1.5rem;
  }

  .welcome-subtitle {
    font-size: 0.9rem;
  }

  .book-appointment-btn {
    padding: 0.75rem 1.25rem;
    font-size: 0.9rem;
  }

  .stats-grid {
    padding: 1rem;
    gap: 0.75rem;
  }

  .stat-card {
    padding: 0.75rem;
  }

  .stat-value {
    font-size: 1.25rem;
  }

  .stat-detail {
    font-size: 0.8rem;
  }

  .appointments-section,
  .visits-section {
    display: block;
    padding: 1rem;
    max-width: 100%;
  }

  .appointments-list,
  .visits-list {
    display: block;
  }

  .appointment-card,
  .visit-card {
    padding: 0.75rem;
    margin-top: 10px;
  }

  .appointment-icon,
  .visit-avatar {
    width: 40px;
    height: 40px;
    font-size: 1rem;
  }

  .appointment-title,
  .visit-title {
    font-size: 1rem;
  }

  .appointment-provider,
  .visit-date {
    font-size: 0.8rem;
  }

  .appointment-date,
  .appointment-time {
    font-size: 0.8rem;
  }

  .status-badge {
    font-size: 0.7rem;
    padding: 0.2rem 0.5rem;
  }

  .action-btn,
  .book-again-btn {
    padding: 0.4rem 0.8rem;
    font-size: 0.8rem;
  }

  .modal-content {
    max-width: 95%;
    padding: 0.75rem;
  }

  .modal-header {
    padding: 0.75rem;
  }

  .modal-header h3 {
    font-size: 1.1rem;
  }

  .close-btn {
    width: 30px;
    height: 30px;
    font-size: 1.25rem;
  }

  .booking-form {
    padding: 0.75rem;
  }

  .form-input,
  .form-textarea {
    padding: 0.75rem;
    font-size: 0.9rem;
  }

  .form-label {
    font-size: 0.8rem;
  }

  .current-appointment-info {
    padding: 0.75rem;
  }

  .current-appointment-info h4 {
    font-size: 0.9rem;
  }

  .current-appointment-info p {
    font-size: 0.8rem;
  }

  .modal-actions {
    padding: 0.75rem;
  }
}
</style>
