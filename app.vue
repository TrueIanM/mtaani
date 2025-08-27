<!--
  AppHeader.vue
  Responsive navigation header with search, cart, and collapsible side menu.
-->

<template>
  <div>
    <header>
      <nav>
        <!-- Top logo -->
        <div class="top">
          <div class="top-logo">
            <NuxtLink to="/">
              <img
                alt="Family logo"
                class="logo"
                src="@/assets/familylogo.png"
              />
            </NuxtLink>
          </div>
        </div>

        <!-- Center navigation: search, cart, menu toggle -->
        <div class="center">
          <div class="container">
            <div class="hide-search">
              <div class="buts">
                <!-- Search bar -->
                <div class="search-wrapper">
                  <input
                    type="text"
                    ref="search_input"
                    class="search-input"
                    :class="{ active: open }"
                  />
                  <button
                    @click="searchClick"
                    class="search-btn"
                    :class="{ active: open }"
                    :style="{ opacity: opacity }"
                  >
                    <FontAwesomeIcon v-if="open" icon="fa-solid fa-xmark" />
                    <FontAwesomeIcon
                      v-else
                      icon="fa-solid fa-magnifying-glass"
                    />
                  </button>
                </div>

                <!-- Cart button -->
                <button @click="openCart" class="items_cart">
                  <FontAwesomeIcon icon="fa-solid fa-cart-shopping" />
                  <div class="items_num">0</div>
                </button>

                <!-- Side menu toggle -->
                <button @click="side = !side">
                  <FontAwesomeIcon icon="fa-solid fa-bars-staggered" />
                </button>
              </div>
            </div>
          </div>

          <!-- Desktop menu -->
          <div class="bottom">
            <div class="menu">
              <ul class="menu-items">
                <li class="menu-item slider">
                  <NuxtLink to="/brand/Tecno">Tecno</NuxtLink>
                </li>
                <li class="menu-item slider">
                  <NuxtLink to="/brand/Infinix">Infinix</NuxtLink>
                </li>
                <li class="menu-item slider">
                  <NuxtLink to="/brand/nokia">Nokia</NuxtLink>
                </li>
                <li class="menu-item slider">
                  <NuxtLink to="/brand/Oppo">Oppo</NuxtLink>
                </li>
                <li class="menu-item slider">
                  <NuxtLink to="/brand/Oneplus">Oneplus</NuxtLink>
                </li>
                <li class="menu-item slider">
                  <NuxtLink to="/brand/Realme">Realme</NuxtLink>
                </li>
                <li class="menu-item slider">
                  <NuxtLink to="/brand/Xiaoami">Xiaoami</NuxtLink>
                </li>
                <li class="menu-item slider">
                  <NuxtLink to="/brand/Vivo">Vivo</NuxtLink>
                </li>
                <li class="menu-item slider">
                  <NuxtLink to="/brand/Samsung">Samsung</NuxtLink>
                </li>
                <li class="menu-item slider">
                  <NuxtLink to="/brand/Apple">Apple</NuxtLink>
                </li>
                <li class="menu-item slider">
                  <NuxtLink to="/brand/Huawei">Huawei</NuxtLink>
                </li>
                <li class="menu-item slider">
                  <NuxtLink to="/brand/Google">Google</NuxtLink>
                </li>
                <li class="menu-item slider">
                  <NuxtLink to="/brand/Itel">Itel</NuxtLink>
                </li>

                <!-- Dropdowns for Laptops, Computers, Accessories omitted for brevity -->
              </ul>
            </div>
          </div>
        </div>
      </nav>

      <!-- Side panel menu -->
      <div class="side-panel" :class="{ close_panel: side }">
        <button class="close-menu" @click="side = !side">
          <FontAwesomeIcon icon="fa-solid fa-xmark" />
        </button>
        <ul class="side-list">
          <!-- Side menu items replicate main navigation -->
        </ul>
      </div>

      <!-- Overlay -->
      <div
        class="overlay"
        :class="{ show: !side, hide: side }"
        @click="side = !side"
      ></div>
    </header>

    <!-- Main content and footer -->
    <div class="body-footer">
      <NuxtLayout>
        <NuxtPage />
      </NuxtLayout>
      <Footer />
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from "vue";
import { useRouter } from "vue-router";
import Footer from "@/components/Footer.vue";

const open = ref(false);
const opacity = ref(1);
const side = ref(true);
const search_input = ref(null);
const iconSize = ref("50px");

const router = useRouter();

const updateIconSize = () => {
  const screenWidth = window.innerWidth;
  iconSize.value = `${Math.max(20, screenWidth / 20)}px`;
};

onMounted(() => {
  updateIconSize();
  window.addEventListener("resize", updateIconSize);
});

onUnmounted(() => {
  window.removeEventListener("resize", updateIconSize);
});

function searchClick() {
  open.value = !open.value;
  opacity.value = 0.0;
  setTimeout(() => {
    opacity.value = 1;
    search_input.value.focus();
  }, 300);
}

function openCart() {
  router.push("/cart");
}
</script>

<style>
.special-btn {
  background: var(--color-primary);
  color: var(--color-text-inverse);
  padding: 10px 20px;
  border-radius: 5px;
  font-weight: 600;
  margin-right: 30px;
}
.special-btn:hover {
  background: var(--color-text-inverse);
}
.flex-nav {
  display: flex;
  align-items: center;
}
.main-container {
  position: relative;
}
.white_bg {
  background-color: #fff;
  color: var(--color-text);
  border-bottom: 1px solid var(--color-border);
}
.white_bg .hamburger-top,
.white_bg .hamburger-middle,
.white_bg .hamburger-bottom {
  background: var(--color-text);
}

a {
  text-decoration: none;
  color: var(--color-text-inverse);
  font-weight: 600;
}
.white_bg ul li a {
  color: var(--color-text);
}
a:hover {
  color: var(--color-primary-light);
}

ul {
  list-style: none;
}

/* Header/Navbar */
.main-header {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 1000;
  display: flex;
  justify-content: space-between;
  align-items: center;
  text-transform: uppercase;
  height: 80px;
  padding: 0 30px;
  transition: background-color 0.6s ease;
}

/* Logo */
.logo {
  width: 60px;
  height: auto;
}

.logo img {
  display: block;
  width: 100%;
  height: auto;
}
.hamburger {
  position: fixed;
  top: 40px;
  right: 20px;
  z-index: 1005;
  cursor: pointer;
  width: 20px;
  height: 20px;
  background: none;
  border: none;
}
.hamburger-top,
.hamburger-middle,
.hamburger-bottom {
  position: absolute;
  width: 20px;
  height: 2px;
  top: 0;
  left: 0;
  background: var(--color-text-inverse);
  transition: all 0.5s;
}

.hamburger-middle {
  transform: translateY(5px);
}

.hamburger-bottom {
  transform: translateY(10px);
}

.open {
  transform: rotate(90deg);
}
.open .hamburger-top,
.open .hamburger-middle,
.open .hamburger-bottom {
  background: var(--color-primary);
}

.open .hamburger-top {
  transform: rotate(45deg) translateY(6px) translateX(6px);
}

.open .hamburger-middle {
  display: none;
}

.open .hamburger-bottom {
  transform: rotate(-45deg) translateY(6px) translateX(-6px);
}

/* Desktop Menu */
.desktop-main-menu {
  margin-right: 50px;
  display: none;
  transition: background-color 0.3s ease;
}

.desktop-main-menu ul {
  display: flex;
}

.desktop-main-menu ul li {
  position: relative;
  margin-right: 20px;
  padding-bottom: 2px;
}
.overlay_show {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  z-index: 1003;
}

/* Menu item bottom border */
.desktop-main-menu ul li a::after {
  content: "";
  position: absolute;
  bottom: 0;
  left: 0;
  width: 100%;
  height: 1px;
  background: var(--color-primary);
  transform: scaleX(0);
  transition: transform 0.6s cubic-bezier(0.19, 1, 0.22, 1);
  transform-origin: right center;
}

.desktop-main-menu ul li a:hover::after {
  transform: scaleX(1);
  transform-origin: left center;
  transition-duration: 0.4s;
}
.show_menu {
  transform: translateX(0);
}
.hide_menu {
  transform: translateX(100%);
}
.mobile-main-menu {
  position: fixed;
  top: 0;
  right: 0;
  width: 350px;
  height: 100%;
  background: #000;
  z-index: 1004;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: transform 0.6s cubic-bezier(0.19, 1, 0.22, 1);
}
.mobile-main-menu ul {
  display: flex;
  flex-direction: column;
  align-items: end;
  justify-content: center;
  padding: 50px;
  width: 100%;
}

.mobile-main-menu ul li {
  margin-bottom: 20px;
  font-size: 18px;
  text-transform: uppercase;
  border-bottom: 1px #555 dotted;
  width: 100%;
  text-align: right;
  padding-bottom: 8px;
}

.mobile-main-menu ul li a {
  transition: color 0.6s;
}

.mobile-main-menu ul li a:hover {
  color: var(--color-primary-light);
}
.body-footer {
  width: 100%;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  height: 100vh;
  position: relative;
}
@media screen and (min-width: 768px) {
  .desktop-main-menu {
    display: block;
  }
}
</style>
