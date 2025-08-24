<template>
  <div id="app">
    <!-- Hero Section -->
    <section class="hero" id="home">
      <div class="hero-content">
        <div class="hero-text">
          <h1>
            Your Journey to<br />
            <span class="highlight">Wellness Begins</span>
          </h1>
          <p>
            Discover luxury spa treatments and wellness therapies designed to
            restore your natural glow and inner peace.
          </p>
          <div class="hero-actions">
            <NuxtLink to="/booking"
              ><button class="cta-btn">Book Your Experience</button></NuxtLink
            >
            <NuxtLink to="/services"
              ><button class="explore-btn">Explore Services</button></NuxtLink
            >
          </div>
        </div>
      </div>
      <div class="hero-image">
        <div class="spa-room"></div>
      </div>
    </section>

    <!-- Services Section -->
    <section class="services" id="services">
      <div class="container">
        <div class="section-header">
          <h2>Our Signature Services</h2>
          <p>
            Experience transformative treatments designed to nurture your body,
            mind, and spirit
          </p>
        </div>

        <div class="service-features">
          <div class="feature">
            <span class="icon"><Icon name="mdi:star" size="30" /></span>
            <span>Premium Products</span>
          </div>
          <div class="feature">
            <span class="icon"><Icon name="mdi:leaf" size="30" /></span>
            <span>Natural Ingredients</span>
          </div>
          <div class="feature">
            <span class="icon"><Icon name="mdi:users" size="30" /></span>
            <span>Expert Therapists</span>
          </div>
        </div>

        <div class="services-grid">
          <div class="service-card">
            <div class="service-image massage-img"></div>
            <div class="service-content">
              <h3>Therapeutic Massage</h3>
              <p>
                Relieve tension and restore balance with our signature massage
                therapies.
              </p>
              <div class="service-details">
                <span class="duration">60-90 minutes</span>
                <div class="price-tag">From R120</div>
              </div>
              <div class="service-tags">
                <span class="tag deep-tissue">Deep Tissue</span>
                <span class="tag hot-stone">Hot Stone</span>
                <span class="tag aromatherapy">Aromatherapy</span>
              </div>
              <button class="service-btn">Book Now</button>
            </div>
          </div>

          <div class="service-card">
            <div class="service-image facial-img"></div>
            <div class="service-content">
              <h3>Luxury Facials</h3>
              <p>
                Rejuvenate your skin with our customized facial treatments using
                premium products.
              </p>
              <div class="service-details">
                <span class="duration">75-90 minutes</span>
                <div class="price-tag">From R150</div>
              </div>
              <div class="service-tags">
                <span class="tag anti-aging">Anti-Aging</span>
                <span class="tag hydrating">Hydrating</span>
                <span class="tag brightening">Brightening</span>
                <span class="tag acne-treatment">Acne Treatment</span>
              </div>
              <button class="service-btn">Book Now</button>
            </div>
          </div>

          <div class="service-card">
            <div class="service-image nails-img"></div>
            <div class="service-content">
              <h3>Nail Services</h3>
              <p>
                Pamper yourself with our professional manicure and pedicure
                services.
              </p>
              <div class="service-details">
                <span class="duration">45-60 minutes</span>
                <div class="price-tag">From R65</div>
              </div>
              <div class="service-tags">
                <span class="tag manicure">Manicure</span>
                <span class="tag pedicure">Pedicure</span>
                <span class="tag gel-polish">Gel Polish</span>
                <span class="tag nail-art">Nail Art</span>
              </div>
              <button class="service-btn">Book Now</button>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- About Section -->
    <section class="about" id="about">
      <div class="container">
        <div class="about-content">
          <div class="about-text">
            <h2>
              Where Wellness<br /><span class="highlight">Meets Luxury</span>
            </h2>
            <p>
              At GlowTime, we believe that self-care is not a luxury—it's a
              necessity. Our sanctuary combines ancient wellness traditions with
              modern techniques to create transformative experiences that
              nurture your body, mind, and spirit.
            </p>
            <p>
              Founded with a passion for holistic wellness, we've created a
              space where you can escape the everyday and reconnect with your
              inner peace. Every treatment is personalized to your unique needs,
              ensuring you leave feeling renewed and revitalized.
            </p>
          </div>

          <div class="about-features">
            <div class="feature-grid">
              <div class="feature-item">
                <div class="feature-icon">
                  <Icon name="mdi:leaf" size="30" />
                </div>
                <h4>Natural Wellness</h4>
                <p>
                  We use only the finest natural products at our treatments.
                </p>
              </div>
              <div class="feature-item">
                <div class="feature-icon">
                  <Icon name="mdi:heart" size="30" />
                </div>
                <h4>Personalized Care</h4>
                <p>
                  Every treatment is tailored to meet your unique needs and
                  preferences.
                </p>
              </div>
              <div class="feature-item">
                <div class="feature-icon">
                  <Icon name="mdi:stars" size="30" />
                </div>
                <h4>Luxury Experience</h4>
                <p>
                  Indulge in our premium spa facilities with our premium luxury
                  treatments.
                </p>
              </div>
              <div class="feature-item">
                <div class="feature-icon">
                  <Icon name="mdi:users" size="30" />
                </div>
                <h4>Expert Therapists</h4>
                <p>
                  Our certified therapists bring years of experience and passion
                  to every session.
                </p>
              </div>
            </div>
          </div>
        </div>

        <div class="stats">
          <div class="stat-item">
            <div class="stat-number">500+</div>
            <div class="stat-label">Happy Clients</div>
          </div>
          <div class="stat-item">
            <div class="stat-number">5+</div>
            <div class="stat-label">Years Experience</div>
          </div>
          <div class="stat-item">
            <div class="stat-number">15+</div>
            <div class="stat-label">Treatments</div>
          </div>
        </div>
      </div>
    </section>

    <!-- Contact Section -->
    <section class="contact" id="contact">
      <div class="container">
        <div class="section-header">
          <h2>Get in Touch</h2>
          <p>
            Ready to begin your wellness journey? Contact us to book your
            appointment or learn more about our services.
          </p>
        </div>

        <div class="contact-content">
          <div class="contact-info">
            <div class="contact-item">
              <div class="contact-icon">
                <Icon name="mdi:location" size="30" />
              </div>
              <div>
                <h4>Visit Us</h4>
                <p>123 Wellness Street<br />Serenity, Nature, CA 90210</p>
              </div>
            </div>
            <div class="contact-item">
              <div class="contact-icon">
                <Icon name="mdi:phone" size="30" />
              </div>
              <div>
                <h4>Call Us</h4>
                <p>(555) 123-GLOW<br />(555) 123-4569</p>
              </div>
            </div>
            <div class="contact-item">
              <div class="contact-icon">
                <Icon name="mdi:email" size="30" />
              </div>
              <div>
                <h4>Email Us</h4>
                <p>booking@glowtime.com<br />info@glowtime.com</p>
              </div>
            </div>
            <div class="contact-item">
              <div class="contact-icon">
                <Icon name="mdi:clock" size="30" />
              </div>
              <div>
                <h4>Hours</h4>
                <p>
                  Mon-Sat: 9:00 AM - 8:00 PM<br />Sunday: 10:00 AM - 6:00 PM
                </p>
              </div>
            </div>
          </div>

          <div class="contact-form">
            <h3>Send us a Message</h3>
            <form @submit.prevent="submitForm">
              <div class="form-row">
                <input
                  type="text"
                  placeholder="First Name"
                  v-model="form.firstName"
                  required
                />
                <input
                  type="text"
                  placeholder="Last Name"
                  v-model="form.lastName"
                  required
                />
              </div>
              <input
                type="email"
                placeholder="Email"
                v-model="form.email"
                required
              />
              <input type="tel" placeholder="Phone" v-model="form.phone" />
              <textarea
                placeholder="Tell us about your wellness goals or ask any questions..."
                v-model="form.message"
                rows="5"
              ></textarea>
              <button type="submit" class="submit-btn">Send Message</button>
            </form>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script>
import { ref, reactive } from "vue";

export default {
  name: "GlowTimeApp",
  setup() {
    const form = reactive({
      firstName: "",
      lastName: "",
      email: "",
      phone: "",
      message: "",
    });

    const submitForm = () => {
      // Handle form submission
      console.log("Form submitted:", form);
      alert("Thank you for your message! We will contact you soon.");

      // Reset form
      Object.keys(form).forEach((key) => {
        form[key] = "";
      });
    };

    return {
      form,
      submitForm,
    };
  },
};
</script>

<style scoped>
#app {
  background: var(--background);
  font-family: system-ui, -apple-system, sans-serif;
  color: var(--dark);
  margin: 0;
  padding: 0;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

/* Hero Section */
.hero {
  background: var(--hero), url("/assets/Hero.jpeg");
  display: flex;
  align-items: center;
  min-height: 100vh;
  padding-top: 80px;
  background-repeat: no-repeat;
  background-size: cover;
  background-position: center;
}

.hero-content {
  flex: 1;
  padding: 2rem;
  max-width: 600px;
}

.hero-text h1 {
  font-size: 3.5rem;
  font-weight: 700;
  line-height: 1.2;
  margin-bottom: 1.5rem;
  color: var(--card);
}

.highlight {
  color: var(--gold);
}

.hero-text p {
  font-size: 1.3rem;
  color: var(--card);
  margin-bottom: 2rem;
  line-height: 1.6;
}

.hero-actions {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.cta-btn {
  background: var(--gold);
  color: var(--dark);
  border: none;
  padding: 1rem 2rem;
  border-radius: 10px;
  font-size: 1.1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
}

.cta-btn:hover {
  background: var(--gold);
  transform: scale(1.1);
  box-shadow: 0 10px 30px rgba(44, 85, 48, 0.3);
}

.explore-btn {
  background: var(--background);
  color: var(--green);
  border: none;
  padding: 1rem 2rem;
  border-radius: 10px;
  font-size: 1.1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
}

.explore-btn:hover {
  transform: scale(1.1);
  box-shadow: 0 10px 30px rgba(44, 85, 48, 0.3);
}

/* Services Section */
.services {
  padding: 5rem 0;
}

.section-header {
  text-align: center;
  margin-bottom: 3rem;
}

.section-header h2 {
  font-size: 2.5rem;
  font-weight: 700;
  color: var(--dark);
  margin-bottom: 1rem;
}

.section-header p {
  font-size: 1.1rem;
  color: var(--greyish);
  max-width: 600px;
  margin: 0 auto;
}

.service-features {
  display: flex;
  justify-content: center;
  gap: 3rem;
  margin-bottom: 3rem;
}

.feature {
  background: var(--greenshade);
  display: flex;
  padding: 0.3rem 0.8rem;
  border-radius: 10px;
  align-items: center;
  gap: 0.5rem;
  font-weight: 500;
  color: var(--green-glow);
}

.icon {
  font-size: 1.2rem;
}

.services-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 2rem;
  margin-top: 3rem;
}

.service-card {
  background: var(--cards);
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 10px 10px rgba(0, 0, 0, 0.3);
  transition: all 0.3s;
}

.service-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.15);
}

.service-image {
  height: 250px;
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}

.massage-img {
  background-image: url("/assets/Massage.jpeg");
}

.facial-img {
  background-image: url("/assets/Facials.jpeg");
}

.nails-img {
  background-image: url("/assets/Nails.jpg");
}

.service-content {
  padding: 2rem;
}

.service-content h3 {
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--dark);
  margin-bottom: 1rem;
}

.service-content p {
  color: var(--greyish);
  margin-bottom: 1.5rem;
  line-height: 1.6;
}

.service-details {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.duration {
  color: var(--green-glow);
  font-size: 0.9rem;
}

.price-tag {
  background: var(--green);
  color: var(--card);
  padding: 0.3rem 0.8rem;
  border-radius: 8px;
  font-weight: 600;
  font-size: 0.9rem;
}

.service-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-bottom: 1.5rem;
}

.tag {
  background: var(--greenshade);
  color: var(--green);
  padding: 0.3rem 0.8rem;
  border-radius: 8px;
  font-size: 0.8rem;
  font-weight: 500;
}

.service-btn {
  width: 100%;
  background: var(--greens);
  color: var(--card);
  border: none;
  padding: 1rem;
  border-radius: 15px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
}

.service-btn:hover {
  background: var(--green);
  transform: translateY(-2px);
}

/* About Section */
.about {
  padding: 5rem 0;
}

.about-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: start;
}

.about-text h2 {
  font-size: 2.5rem;
  font-weight: 700;
  color: var(--dark);
  margin-bottom: 2rem;
  line-height: 1.2;
}

.gradient-text {
  color: var(--green);
}

.about-text p {
  color: var(--greyish);
  margin-bottom: 1.5rem;
  line-height: 1.7;
  font-size: 1.1rem;
}

.feature-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2rem;
}

.feature-item {
  text-align: center;
  padding: 1.5rem;
}

.feature-icon {
  color: var(--green);
  font-size: 2rem;
  margin-bottom: 1rem;
}

.feature-item h4 {
  color: var(--dark);
  margin-bottom: 0.5rem;
  font-weight: 600;
}

.feature-item p {
  color: var(--greyish);
  font-size: 0.9rem;
  line-height: 1.5;
}

.stats {
  display: flex;
  justify-content: center;
  gap: 4rem;
  margin-top: 4rem;
  padding: 2rem;
}

.stat-item {
  text-align: center;
}

.stat-number {
  font-size: 2.5rem;
  font-weight: 700;
  color: var(--green);
}

.stat-label {
  color: var(--greyish);
  font-weight: 500;
  margin-top: 0.5rem;
}

/* Contact Section */
.contact {
  padding: 5rem 0;
}

.contact-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  margin-top: 3rem;
}

.contact-info {
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

.contact-item {
  display: flex;
  gap: 1rem;
  align-items: flex-start;
}

.contact-icon {
  color: var(--green);
  display: flex;
  align-items: center;
  justify-content: center;
}

.contact-item h4 {
  color: var(--dark);
  font-weight: 600;
  margin-bottom: 0.5rem;
}

.contact-item p {
  color: var(--greyish);
  line-height: 1.5;
}

.contact-form {
  background: var(--cards);
  padding: 2rem;
  border-radius: 20px;
}

.contact-form h3 {
  color: var(--dark);
  margin-bottom: 1.5rem;
  font-weight: 600;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
  margin-bottom: 1rem;
}

.contact-form .form-row input {
  flex: 1;
}

.contact-form input,
.contact-form textarea {
  box-sizing: border-box;
  width: 100%;
  padding: 1rem;
  border: 2px solid var(--grey);
  border-radius: 10px;
  font-size: 1rem;
  margin-bottom: 1rem;
  transition: border-color 0.3s;
}

.contact-form input:focus,
.contact-form textarea:focus {
  outline: none;
  border-color: var(--green);
}

.submit-btn {
  width: 100%;
  background: var(--greens);
  color: var(--card);
  border: none;
  padding: 1rem;
  border-radius: 15px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
}

.submit-btn:hover {
  background: var(--green);
  transform: translateY(-2px);
}

@media (max-width: 768px) {
  .container {
    padding: 0 15px;
  }

  .hero {
    min-height: 80vh;
    padding-top: 60px;
  }

  .hero-content {
    padding: 1.5rem;
    max-width: 100%;
  }

  .hero-text h1 {
    font-size: 2.5rem;
  }

  .hero-text p {
    font-size: 1.1rem;
  }

  .hero-actions {
    flex-direction: column;
    align-items: stretch;
    gap: 0.75rem;
  }

  .cta-btn,
  .explore-btn {
    width: 100%;
    padding: 0.75rem;
    font-size: 1rem;
  }

  .services {
    padding: 3rem 0;
  }

  .section-header h2 {
    font-size: 2rem;
  }

  .section-header p {
    font-size: 1rem;
  }

  .service-features {
    flex-direction: column;
    gap: 1rem;
  }

  .services-grid {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }

  .service-card {
    margin: 0 auto;
  }

  .service-image {
    height: 200px;
  }

  .about {
    padding: 3rem 0;
  }

  .about-content {
    grid-template-columns: 1fr;
    gap: 2rem;
  }

  .about-text h2 {
    font-size: 2rem;
  }

  .feature-grid {
    grid-template-columns: 1fr;
  }

  .stats {
    flex-direction: column;
    gap: 2rem;
    padding: 1.5rem;
  }

  .contact {
    padding: 3rem 0;
  }

  .contact-content {
    grid-template-columns: 1fr;
    gap: 2rem;
  }

  .contact-form {
    padding: 1.5rem;
  }

  .form-row {
    grid-template-columns: 1fr;
  }

  .contact-form input,
  .contact-form textarea {
    padding: 0.75rem;
    font-size: 0.9rem;
  }
}

@media (max-width: 480px) {
  .container {
    padding: 0 10px;
  }

  .hero {
    min-height: 60vh;
    padding-top: 40px;
  }

  .hero-content {
    padding: 1rem;
  }

  .hero-text h1 {
    font-size: 1.8rem;
    margin-bottom: 1rem;
  }

  .hero-text p {
    font-size: 0.9rem;
    margin-bottom: 1.5rem;
  }

  .cta-btn,
  .explore-btn {
    padding: 0.8rem;
    font-size: 0.9rem;
  }

  .services {
    padding: 2rem 0;
  }

  .section-header h2 {
    font-size: 1.5rem;
  }

  .section-header p {
    font-size: 0.9rem;
  }

  .service-features {
    gap: 0.75rem;
  }

  .feature {
    padding: 0.2rem 0.6rem;
    font-size: 0.9rem;
  }

  .services-grid {
    gap: 1rem;
  }

  .service-image {
    height: 300px;
  }

  .service-content {
    padding: 1.5rem;
  }

  .service-content h3 {
    font-size: 1.25rem;
  }

  .service-content p {
    font-size: 0.9rem;
  }

  .duration,
  .price-tag {
    font-size: 0.8rem;
  }

  .service-btn {
    padding: 0.75rem;
    font-size: 0.9rem;
  }

  .about {
    padding: 2rem 0;
  }

  .about-text h2 {
    font-size: 1.5rem;
    margin-bottom: 1rem;
  }

  .about-text p {
    font-size: 0.9rem;
  }

  .feature-item {
    padding: 1rem;
  }

  .feature-icon {
    font-size: 1.5rem;
  }

  .feature-item h4 {
    font-size: 1rem;
  }

  .feature-item p {
    font-size: 0.8rem;
  }

  .stats {
    gap: 1.5rem;
    padding: 1rem;
  }

  .stat-number {
    font-size: 2rem;
  }

  .stat-label {
    font-size: 0.9rem;
  }

  .contact {
    padding: 2rem 0;
  }

  .contact-form {
    padding: 1rem;
  }

  .contact-form h3 {
    font-size: 1.25rem;
  }

  .contact-item h4 {
    font-size: 1rem;
  }

  .contact-item p {
    font-size: 0.9rem;
  }

  .submit-btn {
    padding: 0.75rem;
    font-size: 0.9rem;
  }
}
</style>
