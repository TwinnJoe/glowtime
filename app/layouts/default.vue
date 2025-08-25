```vue
<template>
  <div :class="['wrapper', { 'no-header-footer': !hideHeaderAndFooter }]">
    <!-- Header Navigation -->
    <header v-if="hideHeaderAndFooter" class="header">
      <nav class="navbar">
        <div class="nav-brand">
          <h1 class="gradient-text">GlowTime</h1>
        </div>
        <button
          class="burger-btn"
          :class="{ active: isMenuOpen }"
          @click="toggleMenu"
          aria-label="Toggle navigation menu"
        >
          <span class="burger-icon"></span>
        </button>
        <div
          class="nav-menu-container"
          :class="{ 'nav-menu--open': isMenuOpen }"
        >
          <ul class="nav-menu">
            <li><NuxtLink to="/" @click="closeMenu">Home</NuxtLink></li>
            <li>
              <NuxtLink to="/#services" @click="closeMenu">Services</NuxtLink>
            </li>
            <li><NuxtLink to="/#about" @click="closeMenu">About</NuxtLink></li>
            <li>
              <NuxtLink to="/#contact" @click="closeMenu">Contact</NuxtLink>
            </li>
          </ul>
          <div class="nav-actions">
            <NuxtLink to="/signup" class="sign-in" @click="closeMenu"
              >Sign In</NuxtLink
            >
            <NuxtLink to="/booking" @click="closeMenu">
              <button class="book-btn">Book Now</button>
            </NuxtLink>
          </div>
        </div>
      </nav>
    </header>

    <!-- Main Content -->
    <main class="main-content">
      <NuxtPage />
    </main>

    <!-- Footer -->
    <footer v-if="hideHeaderAndFooter" class="footer">
      <div class="container">
        <div class="footer-content">
          <div class="footer-brand">
            <h3>GlowTime</h3>
            <p>
              Your sanctuary for wellness and rejuvenation. Experience luxury
              treatments designed to restore your natural glow.
            </p>
          </div>

          <div class="link-group">
            <h4>Quick Links</h4>
            <ul>
              <li><a href="#services">Services</a></li>
              <li><a href="#about">About</a></li>
              <li><a href="#contact">Contact</a></li>
              <li><a href="#">Gift Cards</a></li>
            </ul>
          </div>

          <div class="link-group">
            <h4>Connect</h4>
            <p>Follow us for wellness tips</p>
            <div class="social-links">
              <a href="#">Instagram</a>
              <a href="#">Facebook</a>
              <a href="#">Twitter</a>
            </div>
          </div>
        </div>

        <div class="footer-bottom">
          <p>&copy; 2024 GlowTime Spa & Wellness. All rights reserved.</p>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { computed, ref } from "vue";
import { useRoute } from "vue-router";

const route = useRoute();
const isMenuOpen = ref(false);

const hideHeaderAndFooter = computed(() => {
  return !["/signup", "/booking", "/admin", "/customers"].includes(route.path);
});

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value;
};

const closeMenu = () => {
  isMenuOpen.value = false;
};
</script>

<style scoped>
.wrapper {
  margin: 0;
  padding: 0;
  font-family: system-ui, -apple-system, sans-serif;
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

/* When header/footer are hidden */
.wrapper.no-header-footer {
  min-height: 100vh;
}

.main-content {
  flex: 1;
}

/* Special case for signup page */
.wrapper.no-header-footer .main-content {
  padding-top: 0; /* Remove header space */
  margin-top: 0;
}

/* Header */
.header {
  background: var(--background);
  backdrop-filter: blur(10px);
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  box-shadow: 0 2px 20px rgba(0, 0, 0, 0.1);
}

.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 2rem;
  max-width: 1200px;
  margin: 0 auto;
}

.gradient-text {
  color: var(--green);
  font-size: 1.8rem;
  font-weight: 700;
}

.nav-menu-container {
  display: flex;
  flex-direction: row;
  flex-wrap: nowrap;
  align-items: center;
  gap: 1.5rem;
}

.nav-menu {
  display: flex;
  list-style: none;
  gap: 2rem;
}

.nav-menu a {
  text-decoration: none;
  color: var(--dark);
  font-weight: 500;
  transition: color 0.3s;
}

.nav-menu a:hover {
  color: var(--green-glow);
}

.nav-actions {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.sign-in {
  text-decoration: none;
  color: var(--green);
  font-weight: 500;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 10px;
  font-weight: 600;
  cursor: pointer;
}

.sign-in:hover {
  background: var(--goldshade);
  transform: translateY(-3px);
}

.book-btn {
  background: var(--greens);
  color: var(--card);
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 10px;
  font-weight: 600;
  cursor: pointer;
}

.book-btn:hover {
  background: var(--green-glow);
  transform: translateY(-3px);
}

.main-content {
  flex-grow: 1;
  padding-top: 70px;
}

/* Footer */
.footer {
  background: var(--green);
  color: var(--card);
  padding: 3rem;
}

.footer-content {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr;
  gap: 3rem;
  margin-bottom: 2rem;
}

.footer-brand h3 {
  font-size: 1.5rem;
  margin-bottom: 1rem;
  color: var(--gold);
}

.footer-brand p {
  color: var(--grey);
  line-height: 1.6;
}

.link-group h4 {
  margin-bottom: 1rem;
  color: var(--card);
}

.link-group ul {
  list-style: none;
  padding-left: 0;
  margin: 0;
}

.link-group ul li {
  margin-bottom: 0.5rem;
}

.link-group a {
  color: var(--grey);
  text-decoration: none;
  transition: color 0.3s;
}

.link-group a:hover {
  color: var(--card);
}

.social-links {
  display: flex;
  gap: 1rem;
  margin-top: 1rem;
}

.footer-bottom {
  text-align: center;
  padding-top: 2rem;
  border-top: 1px solid var(--green);
  color: var(--grey);
}

/* Burger button styles (needed for responsive menu) */
.burger-btn {
  display: none;
  background: none;
  border: none;
  cursor: pointer;
  padding: 0.5rem;
  z-index: 1100;
}

.burger-icon,
.burger-icon::before,
.burger-icon::after {
  width: 24px;
  height: 3px;
  background: var(--dark);
  transition: all 0.3s ease;
}

.burger-icon {
  position: relative;
  display: block;
}

.burger-icon::before,
.burger-icon::after {
  content: "";
  position: absolute;
  left: 0;
}

.burger-icon::before {
  top: -8px;
}

.burger-icon::after {
  bottom: -8px;
}

.burger-btn.active .burger-icon {
  background: transparent;
}

.burger-btn.active .burger-icon::before {
  transform: rotate(45deg);
  top: 0;
}

.burger-btn.active .burger-icon::after {
  transform: rotate(-45deg);
  bottom: 0;
}

/* Responsive Design for 768px (Tablet) */
@media (max-width: 768px) {
  .navbar {
    flex-direction: row;
    align-items: center;
    padding: 1rem;
    position: relative;
  }

  .nav-brand {
    margin-bottom: 0;
  }

  .gradient-text {
    font-size: 1.5rem;
  }

  .burger-btn {
    display: block;
  }

  .nav-menu-container {
    display: none;
    flex-direction: column;
    width: 100%;
    background: var(--background);
    position: absolute;
    top: 100%;
    left: 0;
    padding: 1rem;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
    z-index: 1000;
  }

  .nav-menu-container.nav-menu--open {
    display: flex;
  }

  .nav-menu {
    flex-direction: column;
    gap: 1rem;
    margin: 0;
    padding: 0;
  }

  .nav-menu a {
    font-size: 1rem;
    padding: 0.5rem 0;
    display: block;
  }

  .nav-actions {
    flex-direction: column;
    gap: 1rem;
    margin-top: 1rem;
  }

  .sign-in,
  .book-btn {
    width: 100%;
    text-align: center;
    padding: 0.75rem;
    font-size: 0.9rem;
    box-sizing: border-box;
  }

  .sign-in {
    background: var(--background);
    border: 1px solid var(--green);
  }

  .book-btn {
    width: 100%;
  }

  .main-content {
    padding-top: 80px;
  }

  .footer {
    padding: 2rem 1rem;
  }

  .footer-content {
    grid-template-columns: 1fr;
    gap: 2rem;
  }

  .footer-brand h3 {
    font-size: 1.3rem;
  }

  .footer-brand p,
  .link-group a {
    font-size: 0.9rem;
  }

  .social-links {
    flex-wrap: wrap;
    gap: 0.75rem;
  }
}

/* Responsive Design for 480px (Mobile) */
@media (max-width: 480px) {
  .navbar {
    padding: 0.75rem;
  }

  .gradient-text {
    font-size: 1.2rem;
  }

  .burger-btn {
    display: block;
  }

  .nav-menu-container {
    padding: 0.75rem;
  }

  .nav-menu a {
    font-size: 0.9rem;
    padding: 0.4rem 0;
  }

  .nav-actions {
    margin-top: 0.75rem;
    gap: 0.75rem;
  }

  .sign-in,
  .book-btn {
    width: 100%;
    font-size: 0.85rem;
    padding: 0.75rem;
    box-sizing: border-box;
  }

  .main-content {
    padding-top: 70px;
  }

  .footer {
    padding: 1.5rem 0.75rem;
  }

  .footer-content {
    gap: 1.5rem;
  }

  .footer-brand h3 {
    font-size: 1.1rem;
  }

  .footer-brand p,
  .link-group a {
    font-size: 0.85rem;
    line-height: 1.4;
  }

  .link-group h4 {
    font-size: 1rem;
  }

  .social-links {
    flex-direction: column;
    gap: 0.5rem;
  }

  .footer-bottom {
    font-size: 0.8rem;
    padding-top: 1.5rem;
  }
}
</style>
