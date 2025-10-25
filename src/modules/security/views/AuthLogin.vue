<script setup lang="ts">
import { ref } from "vue";
import { useRouter } from "vue-router";

import environment from "@/_enviroments/enviroment";
import CustomAlert from "@/components/alerts/CustomAlert.vue";
import RegisterUser from "@/modules/security/components/register-user.vue";
import 'bootstrap-icons/font/bootstrap-icons.css';
import "@/assets/css/nucleo-icons.css";
import "@/assets/css/nucleo-svg.css";
import { loginWithProvider } from "@/firebase/useFirebaseAuth";
import { RouterLink } from "vue-router";

const router = useRouter();


// Referencias para los valores de los inputs
const appVersion = environment.appVersion;
const errorDetails = ref<object | string>({});
const isErrorVisible = ref(false);

const showRegister = ref(false);

const loginOAuth = async (provider: 'google' | 'facebook' | 'apple') => {
  try {
    await loginWithProvider(provider)
    console.log(`Login successful with ${provider}`);
    router.push({ name: 'perfil-user' });

    console.log(`Attempting OAuth login with ${provider}`);
    if (!['google', 'facebook', 'apple'].includes(provider)) {
      throw new Error("Proveedor no soportado");
    }
  } catch (error) {
    console.error(`Error during OAuth login with ${provider}:`, error);
    errorDetails.value = "Error al iniciar sesión con su proveedor." + provider;
    isErrorVisible.value = true;
    return;
  }
}

const handleAlertClose = () => {
  isErrorVisible.value = false;
};
</script>

<template>
  <section class="auth-page">
    <!-- Error Alert -->
    <CustomAlert v-if="isErrorVisible" :message="errorDetails" color="danger" icon="bi bi-exclamation-circle"
      :dismissible="true" :duration="5000" @closed="handleAlertClose" />
    <!-- Login Form -->
    <main class="container-login">
      <article class="login-card">
        <header class="card-header bg-gradient-dark shadow-dark border-radius-lg py-3" v-if="!showRegister">
          <div class="d-flex align-items-center justify-content-center">
            <i class="bi bi-house-fill text-white me-2" style="font-size: 1.5rem;"></i>
            <h1 class="text-white fw-bold text-center mt-2 mb-0">Base App</h1>
          </div>
        </header>
        <section class="card-body body-login">
          <div v-if="!showRegister">
            <h2 class="text-center mb-3 fw-bold" style="font-size:1.15rem;">
              Inicia sesión con Google o Apple.<br>
            </h2>
            <div class="social-login-btns mb-4">
              <button class="btn-social-login google" type="button" @click="loginOAuth('google')">
                <i class=" bi bi-google"></i> Ingresar con Google
              </button>
              <button class="btn-social-login apple" type="button" @click="loginOAuth('apple')">
                <i class=" bi bi-apple"></i> Ingresar con Apple
              </button>
            </div>
            <div class="policy-links">
              <p>Version {{ appVersion }}</p>
            </div>
          </div>
          <!-- Componente RegisterUser modal -->
          <RegisterUser v-if="showRegister" @close="showRegister = false" />
        </section>
      </article>
    </main>
  </section>
</template>

<style scoped>
.auth-page {
  min-height: 100vh;
  width: 100vw;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  background: linear-gradient(135deg, #f5f5f5 0%, #e0e0e0 100%);
}

.auth-page::before {
  content: "";
  position: absolute;
  inset: 0;
  background: rgba(0, 0, 0, 0.05);
  backdrop-filter: blur(2px);
  z-index: 0;
}


.container-login {
  width: 100%;
  max-width: 430px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  z-index: 1;
}

.login-card {
  width: 100%;
  border-radius: 1.3rem;
  overflow: hidden;
  box-shadow: 0 6px 32px 0 rgba(0, 0, 0, 0.15), 0 2px 16px rgba(0, 0, 0, 0.1);
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(6px);
  border: 1.5px solid #d0d0d0;
}

.body-login {
  background-color: transparent;
  padding: 2.2rem 1.7rem 1.7rem 1.7rem;
  opacity: 1;
}

.social-links {
  gap: 1rem;
}

.divider {
  border: 0;
  height: 1px;
  background-color: rgba(0, 0, 0, 0.1);
  margin: 1rem 0;
  width: 80%;
  margin-left: auto;
  margin-right: auto;
}

.register-link {
  display: inline-block;
  margin-top: 0.5rem;
  color: #333333;
  font-weight: 600;
  text-decoration: underline;
  cursor: pointer;
  transition: color 0.18s;
}

.register-link:hover span {
  color: #1a1a1a;
  text-decoration: underline;
}

.social-login-btns {
  display: flex;
  flex-direction: column;
  gap: 1.1rem;
  margin-bottom: 1.5rem;
}

.btn-social-login {
  display: flex;
  align-items: center;
  gap: 0.9rem;
  border: 1.5px solid #999;
  border-radius: 0.9rem;
  background: #fff;
  color: #222;
  font-size: 1.13rem;
  font-weight: 600;
  padding: 1.05rem 1.1rem;
  cursor: pointer;
  transition: background 0.18s, border 0.18s, box-shadow 0.18s;
  justify-content: center;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
}

.btn-social-login.google .bi-google {
  color: #ea4335;
  font-size: 1.5em;
  margin-right: 0.5rem;
}

.btn-social-login.facebook .bi-facebook {
  color: #1877f3;
  font-size: 1.3em;
}

.btn-social-login.apple .bi-apple {
  color: #222;
  font-size: 1.5em;
  margin-right: 0.5rem;
}

.btn-social-login:hover {
  background: #f5f5f5;
  border-color: #666666;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.15);
}

.divider-text {
  display: flex;
  align-items: center;
  text-align: center;
  color: #666;
  font-size: 1rem;
  margin: 1.2rem 0 1rem 0;
}

.divider-text::before,
.divider-text::after {
  content: "";
  flex: 1;
  border-bottom: 1px solid #ccc;
}

.divider-text:not(:empty)::before {
  margin-right: .7em;
}

.divider-text:not(:empty)::after {
  margin-left: .7em;
}

@media (max-width: 600px) {
  .container-login {
    max-width: 98vw;
    padding: 0 0.5rem;
  }

  .login-card,
  .body-login {
    min-width: unset;
    padding: 1rem 0.5rem;
  }
}

.policy-links {
  margin-top: 1.5rem;
  display: flex;
  flex-direction: column;
  gap: 0.7rem;
  align-items: center;
}

.policy-link {
  color: #333333;
  text-decoration: none;
  font-size: 1.07rem;
  font-weight: 600;
  transition: color 0.2s;
  border-bottom: 1px dotted #666666;
  padding-bottom: 2px;
}

.policy-link:hover {
  color: #1a1a1a;
  border-bottom: 1px solid #666666;
}
</style>
