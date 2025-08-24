<template>
  <div class="spa-services">
    <div class="container">
      <!-- Header -->
      <div class="header">
        <div class="header-title">
          <h1>Our Services</h1>
          <p>Premium spa treatments tailored for you</p>
        </div>
      </div>
      <!-- Service Categories -->
      <div class="service-categories">
        <div
          v-for="category in categories"
          :key="category.id"
          class="category-item"
          :class="{ active: activeCategory === category.id }"
          @click="setActiveCategory(category.id)"
        >
          <i :class="category.icon"></i>
          {{ category.name }}
        </div>
      </div>

      <!-- Services Grid -->
      <TransitionGroup name="fade" tag="div" class="services-grid">
        <div
          v-for="service in filteredServices"
          :key="service.id"
          class="service-card"
        >
          <div
            class="service-image"
            :style="{ backgroundImage: `url(${service.image_url})` }"
          ></div>

          <div class="service-content">
            <div class="service-header">
              <div>
                <h3 class="service-title">{{ service.name }}</h3>
                <div class="service-duration">
                  <i class="far fa-clock"></i>
                  {{ service.duration }} min
                </div>
              </div>
            </div>

            <p class="service-description">{{ service.description }}</p>

            <div class="benefits-section">
              <h4 class="section-title">Benefits</h4>
              <div class="benefits-list">
                <span
                  v-for="benefit in service.benefits"
                  :key="benefit"
                  class="benefit-tag"
                >
                  {{ benefit }}
                </span>
              </div>
            </div>

            <div class="booking-section">
              <div class="price">R {{ service.price }}</div>
              <button class="book-button" @click="bookService(service)">
                Book
              </button>
            </div>
          </div>
        </div>
      </TransitionGroup>

      <!-- Help Section -->
      <div class="help-section">
        <h2>Can't Decide? Let Us Help!</h2>
        <p>
          Book a consultation with our spa specialist to find the perfect
          treatment for your needs.
        </p>
        <div class="help-buttons">
          <button class="help-button" @click="bookConsultation">
            Book Consultation
          </button>
        </div>
      </div>
    </div>

    <!-- Booking Modal -->
    <div
      v-if="showBookingModal"
      class="modal-overlay"
      @click.self="closeBookingModal"
    >
      <div class="booking-modal">
        <div class="modal-header">
          <h2 class="modal-title">Book Your Appointment</h2>
          <p class="modal-subtitle" v-if="selectedService">
            {{ selectedService.title }}
          </p>
          <p class="modal-subtitle" v-else>Consultation</p>
        </div>

        <div class="service-summary" v-if="selectedService">
          <div class="summary-item">
            <span>Service:</span>
            <span>{{ selectedService.title }}</span>
          </div>
          <div class="summary-item">
            <span>Duration:</span>
            <span>{{ selectedService.duration }}</span>
          </div>
          <div class="summary-item">
            <span>Price:</span>
            <span>{{ selectedService.price }}</span>
          </div>
        </div>

        <form @submit.prevent="confirmBooking">
          <div class="form-group">
            <label class="form-label">Full Name</label>
            <input
              type="text"
              class="form-input"
              v-model="booking.name"
              placeholder="Enter your full name"
              required
            />
          </div>

          <div class="form-group">
            <label class="form-label">Email Address</label>
            <input
              type="email"
              class="form-input"
              v-model="booking.email"
              placeholder="Enter your email"
              required
            />
          </div>

          <div class="form-group">
            <label class="form-label">Phone Number</label>
            <input
              type="tel"
              class="form-input"
              v-model="booking.phone"
              placeholder="Enter your phone number"
              required
            />
          </div>

          <div class="form-group">
            <label class="form-label">Preferred Date</label>
            <input
              type="date"
              class="form-input"
              v-model="booking.date"
              :min="minDate"
              :max="maxDate"
              @change="updateAvailableSlots"
              required
            />
          </div>

          <div class="form-group" v-if="booking.date">
            <label class="form-label">Available Time Slots</label>
            <div class="time-slots">
              <div
                v-for="slot in availableSlots"
                :key="slot.time"
                class="time-slot"
                :class="{
                  selected: booking.time === slot.time,
                  unavailable: !slot.available,
                }"
                @click="selectTimeSlot(slot)"
              >
                {{ slot.time }}
              </div>
            </div>
          </div>

          <div class="form-group">
            <label class="form-label">Therapist Preference (Optional)</label>
            <select class="form-select" v-model="booking.therapist">
              <option value="">No preference</option>
              <option
                v-for="therapist in availableTherapists"
                :key="therapist"
                :value="therapist"
              >
                {{ therapist }}
              </option>
            </select>
          </div>

          <div class="form-group">
            <label class="form-label">Special Requests (Optional)</label>
            <textarea
              class="form-input"
              v-model="booking.notes"
              placeholder="Any allergies, preferences, or special requests..."
              rows="3"
              style="resize: vertical"
            ></textarea>
          </div>

          <div class="modal-buttons">
            <button
              type="button"
              class="modal-button btn-cancel"
              @click="closeBookingModal"
            >
              Cancel
            </button>
            <button
              type="submit"
              class="modal-button btn-confirm"
              :disabled="!isBookingValid"
            >
              Confirm Booking
            </button>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "SpaServices",
  data() {
    return {
      activeCategory: "all",
      showBookingModal: false,
      selectedService: null,
      categories: [],
      availableTherapists: [],
      timeSlots: [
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
        "6:00 PM",
        "6:30 PM",
        "7:00 PM",
        "7:30 PM",
      ],
      bookedSlots: {},
      services: [],
      booking: {
        name: "",
        email: "",
        phone: "",
        date: "",
        time: "",
        therapist: "",
        notes: "",
      },
    };
  },
  computed: {
    filteredServices() {
      if (this.activeCategory === "all") {
        return this.services;
      }
      return this.services.filter(
        (service) => service.category === this.activeCategory
      );
    },
    minDate() {
      const today = new Date();
      return today.toISOString().split("T")[0];
    },
    maxDate() {
      const maxDate = new Date();
      maxDate.setMonth(maxDate.getMonth() + 2);
      return maxDate.toISOString().split("T")[0];
    },
    availableSlots() {
      if (!this.booking.date) return [];

      const selectedDate = this.booking.date;
      const bookedForDate = this.bookedSlots[selectedDate] || [];

      return this.timeSlots.map((time) => ({
        time: time,
        available: !bookedForDate.includes(time),
      }));
    },
    isBookingValid() {
      return !!(
        this.booking.name &&
        this.booking.email &&
        this.booking.phone &&
        this.booking.date &&
        this.booking.time
      );
    },
  },
  mounted() {
    this.fetchData();
  },
  methods: {
    async fetchData() {
      try {
        const response = await fetch("/glowtime.json");
        const data = await response.json();
        this.categories = data.categories;
        this.availableTherapists = data.availableTherapists;
        this.bookedSlots = data.bookedSlots;
        this.services = data.services;
      } catch (error) {
        console.error("Error fetching data:", error);
      }
    },
    setActiveCategory(categoryId) {
      this.activeCategory = categoryId;
    },
    goBack() {
      alert("Navigating back to home page...");
    },
    bookAppointment() {
      this.selectedService = null;
      this.resetBookingForm();
      this.showBookingModal = true;
    },
    bookService(service) {
      this.selectedService = service;
      this.resetBookingForm();
      this.showBookingModal = true;
    },
    closeBookingModal() {
      this.showBookingModal = false;
      this.selectedService = null;
      this.resetBookingForm();
    },
    resetBookingForm() {
      Object.assign(this.booking, {
        name: "",
        email: "",
        phone: "",
        date: "",
        time: "",
        therapist: "",
        notes: "",
      });
    },
    updateAvailableSlots() {
      this.booking.time = "";
    },
    selectTimeSlot(slot) {
      if (slot.available) {
        this.booking.time = slot.time;
      }
    },
    confirmBooking() {
      if (!this.isBookingValid) return;

      const bookingDetails = {
        service: this.selectedService
          ? this.selectedService.title
          : "Consultation",
        name: this.booking.name,
        email: this.booking.email,
        phone: this.booking.phone,
        date: this.formatDate(this.booking.date),
        time: this.booking.time,
        therapist: this.booking.therapist || "Any available therapist",
        notes: this.booking.notes,
      };

      if (!this.bookedSlots[this.booking.date]) {
        this.bookedSlots[this.booking.date] = [];
      }
      this.bookedSlots[this.booking.date].push(this.booking.time);

      alert(`Booking Confirmed! 

Service: ${bookingDetails.service}
Date: ${bookingDetails.date}
Time: ${bookingDetails.time}
Therapist: ${bookingDetails.therapist}

A confirmation email has been sent to ${bookingDetails.email}.
You will receive a reminder 24 hours before your appointment.`);

      this.closeBookingModal();
    },
    formatDate(dateString) {
      const date = new Date(dateString);
      return date.toLocaleDateString("en-US", {
        weekday: "long",
        year: "numeric",
        month: "long",
        day: "numeric",
      });
    },
    bookConsultation() {
      this.selectedService = null;
      this.resetBookingForm();
      this.showBookingModal = true;
    },
  },
};
</script>

<style scoped>
.spa-services {
  font-family: system-ui, -apple-system, sans-serif;
  background-color: var(--background);
  margin-top: 40px;
  min-height: 100vh;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
}

.header {
  display: flex;
  margin-bottom: 30px;
}

.header-title {
  flex-grow: 1;
}

.header-title h1 {
  color: var(--green);
  font-size: 35px;
  font-weight: 700;
  margin-bottom: 5px;
}

.header-title p {
  color: var(--greyish);
  font-size: 18px;
}

.service-categories {
  display: flex;
  justify-content: center;
  gap: 30px;
  margin-bottom: 40px;
  flex-wrap: wrap;
}

.category-item {
  display: flex;
  align-items: center;
  color: var(--green);
  background: var(--grey);
  gap: 8px;
  font-weight: 600;
  padding: 12px 20px;
  border-radius: 20px;
  cursor: pointer;
  transition: all 0.3s ease;
  border: 2px solid transparent;
}

.category-item.active {
  background-color: var(--greenshade);
  border-color: var(--green);
}

.category-item:hover {
  background-color: var(--grey);
}

.services-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 30px;
  margin-bottom: 40px;
}

.service-card {
  background: var(--cards);
  border-radius: 15px;
  overflow: hidden;
  box-shadow: 0 5px 20px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s ease;
}

.service-card:hover {
  transform: translateY(-5px);
}

.service-image {
  position: relative;
  height: 300px;
  background-size: cover;
  background-position: center;
}

.service-content {
  padding: 25px;
}

.service-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 15px;
}

.service-title {
  color: var(--dark);
  font-size: 20px;
  font-weight: 600;
  margin-bottom: 5px;
}

.service-duration {
  color: var(--green);
  font-size: 18px;
  display: flex;
  align-items: center;
  gap: 5px;
}

.service-description {
  color: var(--greyish);
  font-size: 16px;
  line-height: 1.5;
  margin-bottom: 20px;
}

.section-title {
  color: var(--dark);
  font-size: 16px;
  font-weight: 600;
  margin-bottom: 10px;
}

.benefits-list {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-bottom: 15px;
}

.benefit-tag {
  background: var(--greenshade);
  color: var(--green);
  padding: 5px 12px;
  border-radius: 8px;
  font-size: 12px;
  font-weight: 500;
}

.booking-section {
  border-top: 1px solid var(--grey);
  padding-top: 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.price {
  font-size: 24px;
  font-weight: 700;
  color: var(--green);
}

.book-button {
  background: var(--greens);
  color: var(--card);
  padding: 12px 24px;
  border: none;
  border-radius: 10px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
}

.book-button:hover {
  background: var(--green);
  transform: translateY(-1px);
}

.help-section {
  background: var(--gold);
  border-radius: 20px;
  padding: 40px;
  text-align: center;
  color: var(--dark);
  margin-top: 50px;
}

.help-section h2 {
  font-size: 24px;
  font-weight: 700;
  margin-bottom: 15px;
}

.help-section p {
  font-size: 16px;
  margin-bottom: 25px;
  opacity: 0.9;
}

.help-buttons {
  display: flex;
  gap: 15px;
  justify-content: center;
  flex-wrap: wrap;
}

.help-button {
  background: var(--gold);
  color: var(--dark);
  border: 2px solid var(--dark);
  padding: 12px 24px;
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-weight: 600;
}

.help-button:hover {
  background: var(--goldshade);
  transform: translateY(-1px);
}

/* Booking Modal Styles */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.7);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.booking-modal {
  background: var(--card);
  border-radius: 20px;
  padding: 40px;
  max-width: 500px;
  width: 90%;
  max-height: 80vh;
  overflow-y: auto;
}

.modal-header {
  text-align: center;
  margin-bottom: 30px;
}

.modal-title {
  color: var(--green);
  font-size: 24px;
  font-weight: 700;
  margin-bottom: 10px;
}

.modal-subtitle {
  color: var(--greyish);
  font-size: 16px;
}

.form-group {
  margin-bottom: 20px;
}

.form-label {
  display: block;
  font-weight: 600;
  margin-bottom: 8px;
  color: var(--dark);
}

.form-input,
.form-select {
  width: 100%;
  padding: 12px 16px;
  background: var(--card);
  border: 2px solid var(--greyish);
  border-radius: 10px;
  font-size: 16px;
  transition: border-color 0.3s;
  box-sizing: border-box;
}

.form-input:focus,
.form-select:focus {
  outline: none;
  border-color: var(--green);
}

.time-slots {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(100px, 1fr));
  gap: 10px;
  margin-top: 10px;
}

.time-slot {
  padding: 12px;
  border: 2px solid #e0e0e0;
  border-radius: 10px;
  text-align: center;
  cursor: pointer;
  transition: all 0.3s;
  background: white;
  font-size: 14px;
}

.time-slot:hover {
  border-color: var(--green);
  background: var(--card);
}

.time-slot.selected {
  background: var(--green);
  color: var(--card);
  border-color: var(--green);
}

.time-slot.unavailable {
  background: var(--grey);
  color: var(--greyish);
  cursor: not-allowed;
}

.modal-buttons {
  display: flex;
  gap: 15px;
  margin-top: 30px;
}

.modal-button {
  flex: 1;
  padding: 15px;
  border-radius: 10px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
  border: none;
}

.btn-cancel {
  background: var(--grey);
  color: var(--red);
}

.btn-cancel:hover {
  background: var(--goldshade);
}

.btn-confirm {
  background: var(--greens);
  color: var(--card);
}

.btn-confirm:hover {
  background: var(--green);
}

.btn-confirm:disabled {
  color: var(--dark);
  background: var(--grey);
  cursor: not-allowed;
}

.service-summary {
  background: var(--grey);
  padding: 20px;
  border-radius: 10px;
  margin-bottom: 20px;
}

.summary-item {
  display: flex;
  justify-content: space-between;
  margin-bottom: 10px;
  font-size: 14px;
}

.summary-item:last-child {
  margin-bottom: 0;
  font-weight: 600;
  border-top: 1px solid var(--greyish);
  padding-top: 10px;
}

/* Animations */
.fade-enter-active,
.fade-leave-active {
  transition: all 0.3s ease;
}

.fade-enter-from {
  opacity: 0;
  transform: translateY(20px);
}

.fade-leave-to {
  opacity: 0;
  transform: translateY(-20px);
}

.fade-move {
  transition: transform 0.3s ease;
}

@media (max-width: 768px) {
  .container {
    padding: 15px;
  }

  .header {
    flex-direction: column;
    align-items: center;
    gap: 10px;
  }

  .header-title h1 {
    font-size: 28px;
  }

  .header-title p {
    font-size: 16px;
  }

  .service-categories {
    gap: 15px;
  }

  .category-item {
    padding: 10px 15px;
    font-size: 14px;
  }

  .services-grid {
    grid-template-columns: 1fr;
    gap: 20px;
  }

  .service-image {
    height: 250px;
  }

  .service-content {
    padding: 20px;
  }

  .service-title {
    font-size: 18px;
  }

  .service-duration {
    font-size: 16px;
  }

  .service-description {
    font-size: 14px;
  }

  .section-title {
    font-size: 14px;
  }

  .benefit-tag {
    font-size: 11px;
  }

  .price {
    font-size: 20px;
  }

  .book-button {
    padding: 10px 20px;
    font-size: 14px;
  }

  .help-section {
    padding: 30px;
    margin-top: 30px;
  }

  .help-section h2 {
    font-size: 20px;
  }

  .help-section p {
    font-size: 14px;
  }

  .help-buttons {
    gap: 10px;
  }

  .help-button {
    padding: 10px 20px;
    font-size: 14px;
  }

  .booking-modal {
    padding: 30px;
    width: 95%;
  }

  .modal-title {
    font-size: 20px;
  }

  .modal-subtitle {
    font-size: 14px;
  }

  .form-input,
  .form-select {
    padding: 10px 14px;
    font-size: 14px;
  }

  .time-slots {
    grid-template-columns: repeat(auto-fit, minmax(80px, 1fr));
    gap: 8px;
  }

  .time-slot {
    padding: 10px;
    font-size: 12px;
  }

  .modal-buttons {
    flex-direction: column;
    gap: 10px;
  }

  .modal-button {
    padding: 12px;
    font-size: 14px;
  }
}

@media (max-width: 480px) {
  .container {
    padding: 10px;
  }

  .header {
    margin-bottom: 20px;
  }

  .header-title h1 {
    font-size: 24px;
  }

  .header-title p {
    font-size: 14px;
  }

  .service-categories {
    gap: 10px;
  }

  .category-item {
    padding: 8px 12px;
    font-size: 12px;
  }

  .services-grid {
    gap: 15px;
  }

  .service-image {
    height: 200px;
  }

  .service-content {
    padding: 15px;
  }

  .service-title {
    font-size: 16px;
  }

  .service-duration {
    font-size: 14px;
  }

  .service-description {
    font-size: 13px;
  }

  .section-title {
    font-size: 13px;
  }

  .benefit-tag {
    font-size: 10px;
    padding: 4px 10px;
  }

  .price {
    font-size: 18px;
  }

  .book-button {
    padding: 8px 16px;
    font-size: 13px;
  }

  .help-section {
    padding: 20px;
    margin-top: 20px;
  }

  .help-section h2 {
    font-size: 18px;
  }

  .help-section p {
    font-size: 13px;
  }

  .help-button {
    padding: 8px 16px;
    font-size: 13px;
  }

  .booking-modal {
    padding: 20px;
    width: 98%;
  }

  .modal-title {
    font-size: 18px;
  }

  .modal-subtitle {
    font-size: 13px;
  }

  .form-group {
    margin-bottom: 15px;
  }

  .form-label {
    font-size: 14px;
  }

  .form-input,
  .form-select {
    padding: 8px 12px;
    font-size: 13px;
  }

  .time-slots {
    grid-template-columns: repeat(auto-fit, minmax(70px, 1fr));
    gap: 6px;
  }

  .time-slot {
    padding: 8px;
    font-size: 11px;
  }

  .modal-buttons {
    margin-top: 20px;
  }

  .modal-button {
    padding: 10px;
    font-size: 13px;
  }

  .service-summary {
    padding: 15px;
  }

  .summary-item {
    font-size: 13px;
  }
}
</style>
